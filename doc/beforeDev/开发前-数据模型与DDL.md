# EasyTrip 数据模型与 DDL（V1）

## 1. 说明
- 数据库：PostgreSQL
- 目标：覆盖 V1 的认证、内容、收藏、外链统计。
- 边界：仅 PGC，UGC 不在本版建模。

## 2. 表结构（DDL 草案）

```sql
create table users (
  id uuid primary key,
  email varchar(255) not null unique,
  password_hash varchar(255) not null,
  preferred_language varchar(16) not null default 'en',
  status varchar(16) not null default 'active',
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table articles (
  id uuid primary key,
  slug varchar(255) not null unique,
  topic varchar(64) not null,
  city varchar(64),
  title varchar(255) not null,
  summary text not null,
  content text not null,
  tags jsonb not null default '[]'::jsonb,
  source_name varchar(255),
  source_url varchar(1024),
  updated_at_source timestamptz,
  disclaimer_type varchar(32),
  status varchar(16) not null default 'draft',
  published_at timestamptz,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table favorites (
  id uuid primary key,
  user_id uuid not null references users(id),
  article_id uuid not null references articles(id),
  created_at timestamptz not null default now(),
  unique(user_id, article_id)
);

create table click_events (
  id uuid primary key,
  user_id uuid references users(id),
  article_id uuid references articles(id),
  target_url varchar(1024) not null,
  source_page varchar(64) not null,
  topic varchar(64),
  city varchar(64),
  user_agent varchar(512),
  ip_hash varchar(128),
  created_at timestamptz not null default now()
);
```

## 3. 索引建议

```sql
create index idx_articles_topic_city_published_at
  on articles(topic, city, published_at desc);

create index idx_articles_tags_gin
  on articles using gin (tags);

create index idx_favorites_user_created_at
  on favorites(user_id, created_at desc);

create index idx_click_events_source_page_created_at
  on click_events(source_page, created_at);

create index idx_click_events_topic_city_created_at
  on click_events(topic, city, created_at);
```

## 4. migration 执行建议
- `001_init_users_articles.sql`
- `002_init_favorites_click_events.sql`
- `003_indexes.sql`

## 5. 验收
- 四张核心表可成功创建与回滚。
- `favorites` 幂等唯一约束生效。
- `click_events` 可支持按页面与模块维度聚合统计。
