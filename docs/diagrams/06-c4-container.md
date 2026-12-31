# 06 — C4 Container

finance-subscriptions-api เป็นบริการเดี่ยวหนึ่งเรื่อง (Subscriptions) มีฐานข้อมูลของตัวเอง โค้ดร่วมมาจาก `platform-cellkit` 2.0.2 ที่ล็อกรุ่นไว้ repo นี้ไม่มีโค้ด API กลางของตัวเอง ถือ `cell.yaml`, migrations, ไฟล์สำหรับปล่อยงาน ขั้นตอนธุรกิจอยู่ใน [01](01-business-process.md)

อ่านจาก commit `c6e6ef7439` เมื่อ 2026-12-31

```mermaid
flowchart TB
  CALLER["ผู้เรียก: เว็บ, MCP, งานอัตโนมัติ (ถือ token ของตัวเอง)"]
  subgraph RW["Railway project finance-subscriptions-api (Docker image เดียว)"]
    API["subscriptions-api: FastAPI, healthcheck /health, หลับเมื่อไม่มีคนใช้"]
  end
  subgraph GH["GitHub Actions"]
    REL["relay-outbox.yml: subscriptions-relay"]
  end
  subgraph LOCAL["เครื่องของเจ้าของ"]
    MCP["subscriptions-mcp: stdio"]
    DBT["subscriptions-db: migrate, provision"]
  end
  DB[("Neon Postgres: 3 ตารางข้อมูล, outbox, RLS ต่อ workspace")]
  EP["empire-platform: สิทธิ์ การบันทึกการทำงาน audit"]
  KF[("Kafka finance.events.v1")]
  CALLER -->|HTTPS, Bearer JWT| API
  MCP -->|HTTPS, token ของผู้เรียก| API
  API -->|role subscriptions_api| DB
  API -->|decide ก่อนอ่าน, execution รอบการเขียน| EP
  DBT -->|role subscriptions_migrator| DB
  API -->|ส่งทันทีหลังเขียน แบบพยายามเท่าที่ได้| KF
  REL -->|role subscriptions_publisher| DB
  REL -->|ส่งที่ค้าง| KF
  KF -->|อ่านเพื่ออัปเดตสำเนาที่ใช้ตรวจการอ้างอิง| API
  KF -->|อัปเดตสำเนา| REL
```

## ส่วนประกอบ

| ส่วน | รันที่ไหน | ทำอะไร |
|---|---|---|
| `subscriptions-api` | Railway | API ของทุกทรัพยากรด้านล่าง ตรวจ JWT เอง แล้วถามสิทธิ์ที่ empire-platform |
| `subscriptions-relay` | GitHub Actions `relay-outbox.yml` | ส่ง event ใน outbox ที่ค้างไป Kafka เริ่มเมื่อ platform-jobs-worker หรือคนสั่ง |
| `subscriptions-mcp` | เครื่องที่เปิด MCP | เครื่องมือ `subscriptions.<resource>.*` เรียก API ด้วย token ของผู้เรียก |
| `subscriptions-db` | เครื่องของเจ้าของ | สร้างฐานข้อมูลและรัน migration ไม่ได้รันเองตอนปล่อย |

## ข้อมูล

| ทรัพยากร | เส้นทาง | ตาราง | ส่ง event |
|---|---|---|---|
| subscription | `/v1/subscriptions` | `subscriptions` | ใช่ |
| subscription-review | `/v1/subscription-reviews` | `subscription_reviews` | ใช่ |
| subscription-alias | `/v1/subscription-aliases` | `subscription_aliases` | ใช่ |

ความสัมพันธ์ในฐานข้อมูลเดียวกัน (foreign key):

```mermaid
erDiagram
  subscription ||--o{ subscription_review : "subscription_id"
  subscription ||--o{ subscription_alias : "subscription_id"
```

อ้างถึงข้อมูลของบริการอื่น ตรวจจากสำเนาที่รับมาทาง event ไม่ได้ถามกันตรง ๆ:

- `subscription.account_id` → `finance-accounts.account`

ช่องที่เก็บ id ไว้เฉย ๆ ไม่มีใครตรวจว่ามีจริง: `subscription.project_id`, `subscription.goal_id`

ลบไม่ได้เมื่อบริการอื่นยังอ้างถึง: `subscription`

## เมื่อบางส่วนล่ม

| ล่ม | ผล |
|---|---|
| empire-platform | อ่านและเขียนไม่ได้ (503) ตั้งใจให้เป็นแบบนี้ เพราะไม่รู้สิทธิ์ก็ไม่ให้ผ่าน `/health` ยังตอบปกติ |
| ฐานข้อมูล Neon | อ่านและเขียนไม่ได้ `/health` ยังตอบปกติ เพราะบอกแค่ว่าโปรแกรมเปิดอยู่ `platform-cellkit` 2.0.2 ยังไม่มี `/readyz` ที่ตรวจฐานข้อมูล |
| Kafka | การเขียนอื่นสำเร็จตามปกติ event ค้างใน outbox แล้วส่งใหม่ในรอบถัดไป แต่การลบ `subscription` และการเขียนที่อ้าง id ซึ่งยังไม่มีในสำเนา ตอบ 503 (`references_unavailable`) |

## ปล่อยและย้อนกลับ

รวมเข้า `main` แล้ว Railway ปล่อยเองหลัง CI ผ่าน ทุกบริการอยู่ Singapore ใกล้ฐานข้อมูล ย้อนกลับด้วยการ redeploy รุ่นก่อนใน Railway ส่วน migration เพิ่มไฟล์ใหม่ต่อท้ายเท่านั้น จึงไม่ย้อนตามโค้ด

Sources: `cell.yaml`, `pyproject.toml`, `.railway/railway.ts`, `Dockerfile`, `db/roles.sql`, `migrations/`, `.github/workflows/relay-outbox.yml`; `platform-cellkit` 2.0.2: `app.py`, `platform.py`, `db.py`, `publisher.py`, `relay.py`, `refs.py`
