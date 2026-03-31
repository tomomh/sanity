# Nghiên Cứu Công Nghệ: Sanity CMS

> **Người nghiên cứu:** Tom
> **Ngày cập nhật:** 01/04/2026
> **Phiên bản:** 1.0

---

## 1. Tổng Quan

### 1.1. Định Nghĩa

**Sanity** là một **Headless CMS** (Content Management System) hiện đại, cung cấp nền tảng quản lý nội dung có cấu trúc với khả năng real-time collaboration và API-first architecture.

### 1.2. Thông Tin Cơ Bản

| Thuộc tính | Giá trị |
|------------|---------|
| **Loại** | Headless CMS / Content Platform |
| **Công ty** | Sanity.io |
| **Pricing** | Free tier + Pay-as-you-go |
| **Website** | [sanity.io](https://www.sanity.io) |
| **Documentation** | [sanity.io/docs](https://www.sanity.io/docs) |
| **GitHub** | [sanity-io/sanity](https://github.com/sanity-io/sanity) |

### 1.3. Headless CMS là gì?

```
+-------------------------------------------------------------+
|                    TRADITIONAL CMS                           |
|  +-------------+    +-------------+    +-------------+      |
|  |   Content   | -> |   Backend   | -> |  Frontend   |      |
|  |   Editor    |    |   (Coupled) |    |  (Coupled)  |      |
|  +-------------+    +-------------+    +-------------+      |
+-------------------------------------------------------------+

+-------------------------------------------------------------+
|                    HEADLESS CMS (Sanity)                     |
|  +-------------+    +-------------+    +-------------+      |
|  |   Sanity    |    |   Content   |    |   Website   |      |
|  |   Studio    | -> |    Lake     | -> |   (Astro)   |      |
|  +-------------+    |    (API)    |    +-------------+      |
|                     |             | -> |  Mobile App |      |
|                     |             |    +-------------+      |
|                     |             | -> |   Any App   |      |
|                     +-------------+    +-------------+      |
+-------------------------------------------------------------+
```

---

## 2. Demo Project

| Thuộc tính | Giá trị |
|------------|---------|
| **Project ID** | `hwdzm0je` |
| **Organization ID** | `orPwvaOha` |
| **Dataset** | `production` |
| **Studio URL** | `https://hwdzm0je.sanity.studio` |
| **Local Path** | `D:\Github\sanity` |

### 2.1. Cách Chạy Demo

```bash
# Clone repository
cd D:\Github\sanity

# Cài đặt dependencies
npm install

# Chạy Studio locally
npm run dev

# Mở browser
# http://localhost:3333
```

### 2.2. Truy Cập Studio Online

- **Sanity Manage:** https://www.sanity.io/manage/project/hwdzm0je
- **Studio:** https://hwdzm0je.sanity.studio

---

## 3. MCP Server (Model Context Protocol)

### 3.1. MCP là gì?

**MCP (Model Context Protocol)** cho phép AI Agents như Claude và Cursor tương tác trực tiếp với Sanity projects thông qua ngôn ngữ tự nhiên.

### 3.2. Tính Năng MCP

| Tính năng | Mô tả |
|-----------|-------|
| **GROQ Queries** | Thực thi queries trực tiếp từ AI |
| **Schema Awareness** | AI hiểu cấu trúc content |
| **Document Management** | Tạo, sửa, xóa documents |
| **Release Management** | Quản lý content releases |
| **Semantic Search** | Tìm kiếm theo ngữ nghĩa |

### 3.3. Cài Đặt MCP cho Claude Code

```bash
# Thêm MCP server vào Claude Code
claude mcp add Sanity -t http https://mcp.sanity.io --scope user
```

### 3.4. Cài Đặt MCP cho Cursor/VS Code

```json
// .cursor/mcp.json hoặc VS Code settings
{
  "mcpServers": {
    "sanity": {
      "url": "https://mcp.sanity.io"
    }
  }
}
```

### 3.5. Cách Sử Dụng

Sau khi cài đặt, bạn có thể yêu cầu AI:
- "Query all blog posts from Sanity"
- "Create a new author document"
- "Update the title of post XYZ"
- "Show me the schema for the post type"

---

## 4. Kiến Trúc

### 4.1. Tổng Quan Kiến Trúc

```
+-------------------------------------------------------------------+
|                         SANITY ECOSYSTEM                           |
|                                                                     |
|   +---------------+         +-------------------------------+      |
|   |               |         |        CONTENT LAKE           |      |
|   |    SANITY     |  HTTP   |  +-------------------------+  |      |
|   |    STUDIO     | <-----> |  |   JSON Documents        |  |      |
|   |   (React)     |   API   |  |   + Assets (CDN)        |  |      |
|   |               |         |  |   + Real-time sync      |  |      |
|   +---------------+         |  +-------------------------+  |      |
|         ^                   |              |                |      |
|         |                   |              | GROQ / GraphQL |      |
|    Schema                   |              v                |      |
|   Definition                |  +-------------------------+  |      |
|                             |  |      Query APIs         |  |      |
|                             |  |   (HTTP / Webhooks)     |  |      |
|                             |  +-------------------------+  |      |
|                             +-------------------------------+      |
|                                            |                        |
|                                            v                        |
|                              +-------------------------+            |
|                              |      FRONTENDS          |            |
|                              |  Next.js / Astro / Vue  |            |
|                              |  Mobile / Any platform  |            |
|                              +-------------------------+            |
+-------------------------------------------------------------------+
```

### 4.2. Content Lake

**Content Lake** là core của Sanity - một cloud-hosted, real-time datastore.

| Đặc điểm | Mô tả |
|----------|-------|
| **Document-based** | Lưu trữ JSON documents, không phải HTML blobs |
| **Schema-flexible** | Schema định nghĩa ở Studio, không phải database constraints |
| **Real-time** | Sync changes instantly across all clients |
| **Globally cached** | CDN-backed cho performance |
| **Referential integrity** | Quản lý references giữa documents tự động |

### 4.3. GROQ Query Language

**GROQ** (Graph-Relational Object Queries) - ngôn ngữ query độc quyền của Sanity.

```groq
// Lấy tất cả blog posts với author info
*[_type == "post"] {
  title,
  slug,
  publishedAt,
  "author": author->{ name, image },
  "categories": categories[]->{ title }
}

// Filter và sort
*[_type == "post" && publishedAt < now()] | order(publishedAt desc) [0...10] {
  title,
  excerpt,
  "imageUrl": mainImage.asset->url
}
```

**So sánh GROQ vs GraphQL vs REST:**

| Tiêu chí | GROQ | GraphQL | REST |
|----------|------|---------|------|
| Learning curve | Trung bình | Cao | Thấp |
| Flexibility | Rất cao | Cao | Thấp |
| Overfetching | Không | Không | Có |
| Schema required | Không | Có | Không |
| Joins/References | Built-in (`->`) | Requires resolvers | Manual |

---

## 5. Các Thành Phần Chính

### 5.1. Sanity Studio

**Sanity Studio** là ứng dụng React-based để quản lý content.

```
+-------------------------------------------------------------+
|                      SANITY STUDIO                           |
|  +---------+  +------------------------------------------+  |
|  |         |  |                                          |  |
|  |  Desk   |  |              Document Editor             |  |
|  |  (Nav)  |  |                                          |  |
|  |         |  |   +--------------------------------+    |  |
|  |  - Posts|  |   |  Title: [________________]     |    |  |
|  |  - Pages|  |   |  Slug:  [________________]     |    |  |
|  |  - Users|  |   |  Body:  [Rich Text Editor]    |    |  |
|  |         |  |   |  Image: [Upload / Select]     |    |  |
|  |         |  |   +--------------------------------+    |  |
|  |         |  |                                          |  |
|  +---------+  +------------------------------------------+  |
+-------------------------------------------------------------+
```

**Đặc điểm:**
- **Customizable:** Có thể tùy chỉnh hoàn toàn bằng React
- **Self-hosted hoặc Cloud:** Deploy anywhere
- **Real-time:** Nhiều người edit cùng lúc
- **TypeScript support:** Full type safety

### 5.2. Schema Definition

Schemas định nghĩa cấu trúc content:

```typescript
// schemas/post.ts
import { defineType, defineField } from 'sanity'

export default defineType({
  name: 'post',
  title: 'Blog Post',
  type: 'document',
  fields: [
    defineField({
      name: 'title',
      title: 'Title',
      type: 'string',
      validation: (Rule) => Rule.required().max(100)
    }),
    defineField({
      name: 'slug',
      title: 'Slug',
      type: 'slug',
      options: { source: 'title' }
    }),
    defineField({
      name: 'author',
      title: 'Author',
      type: 'reference',
      to: [{ type: 'author' }]
    }),
    defineField({
      name: 'body',
      title: 'Body',
      type: 'array',
      of: [{ type: 'block' }]  // Portable Text
    }),
    defineField({
      name: 'mainImage',
      title: 'Main Image',
      type: 'image',
      options: { hotspot: true }
    })
  ]
})
```

### 5.3. Portable Text

**Portable Text** là định dạng rich text của Sanity - structured data thay vì HTML.

```json
{
  "_type": "block",
  "style": "normal",
  "children": [
    {
      "_type": "span",
      "text": "Hello ",
      "marks": []
    },
    {
      "_type": "span",
      "text": "world",
      "marks": ["strong"]
    }
  ]
}
```

**Ưu điểm:**
- Render sang bất kỳ format nào (HTML, React, Markdown, etc.)
- Embed custom components
- Type-safe và portable

### 5.4. Asset Pipeline

```
+--------------+     +--------------+     +--------------+
|   Upload     | --> |   Sanity     | --> |     CDN      |
|   Image      |     |   Asset      |     |   Delivery   |
|              |     |   Pipeline   |     |              |
+--------------+     +--------------+     +--------------+
                            |
                   +--------+--------+
                   |                 |
            +------v------+   +------v------+
            |   On-the-fly |   |   Hotspot   |
            |   Transform  |   |   Cropping  |
            +-------------+   +-------------+
```

**Features:**
- **On-the-fly transformations:** Resize, crop, format conversion
- **Hotspot & crop:** Define focus areas
- **Automatic optimization:** WebP, AVIF support
- **Global CDN:** Fast delivery worldwide

---

## 6. Điểm Mạnh

### 6.1. Developer Experience

| Feature | Benefit |
|---------|---------|
| **TypeScript-first** | Full type safety từ schema đến frontend |
| **Real-time APIs** | Live preview, instant updates |
| **Flexible queries** | GROQ cho phép query chính xác data cần |
| **Local development** | Studio chạy local, connect cloud data |
| **MCP Integration** | AI-powered content management |

### 6.2. Content Modeling

- **Structured content:** JSON thay vì HTML blobs
- **References:** Link documents với nhau dễ dàng
- **Validation:** Custom validation rules
- **Conditional fields:** Show/hide based on other fields

### 6.3. Collaboration

```
+-----------------------------------------------------------+
|                  REAL-TIME COLLABORATION                   |
|                                                            |
|   User A (editing)     User B (viewing)     User C        |
|   +-------------+     +-------------+     +---------+     |
|   | Title: [##] |     | Title: [##] |     | (sees   |     |
|   | typing...   | --> | live update | --> | changes)|     |
|   +-------------+     +-------------+     +---------+     |
|                                                            |
|   * Presence indicators (ai đang online)                  |
|   * Live cursors                                           |
|   * Conflict resolution tự động                           |
+-----------------------------------------------------------+
```

### 6.4. Scalability & Performance

- **Global CDN:** Content served from edge locations
- **Caching:** Smart caching strategies built-in
- **No database management:** Fully managed infrastructure
- **99.9% uptime SLA:** Enterprise reliability

### 6.5. Integrations

| Category | Examples |
|----------|----------|
| **Frameworks** | Next.js, Astro, Nuxt, Remix, SvelteKit |
| **Deployment** | Vercel, Netlify, Cloudflare |
| **E-commerce** | Shopify, Saleor |
| **Search** | Algolia, Elasticsearch |
| **Media** | Cloudinary, MUX (video) |
| **AI Tools** | Claude, Cursor (via MCP) |

---

## 7. Điểm Yếu

### 7.1. Learning Curve

| Aspect | Difficulty | Notes |
|--------|------------|-------|
| Basic usage | Dễ | Studio setup nhanh |
| GROQ mastery | Trung bình | Cú pháp khác SQL/GraphQL |
| Advanced customization | Khó | Cần React knowledge |
| Portable Text rendering | Trung bình | Cần custom components |

### 7.2. Pricing Concerns

| Tier | Limitations |
|------|-------------|
| **Free** | 100K API requests/month, 10GB bandwidth |
| **Growth** | Pay-per-use, có thể costly với high traffic |
| **Enterprise** | Custom pricing |

**Cost factors:**
- API requests (reads + writes)
- Bandwidth
- Asset storage
- Dataset size

### 7.3. Vendor Lock-in

- **GROQ:** Proprietary query language
- **Portable Text:** Cần conversion nếu migrate
- **Content Lake:** Data export possible nhưng không trivial

### 7.4. Không Phù Hợp Với

| Use Case | Lý Do | Alternative |
|----------|-------|-------------|
| Simple blogs | Overkill cho basic needs | WordPress, Ghost |
| Tight budget | Costs scale với usage | Strapi (self-hosted) |
| Offline-first | Requires internet | Local CMS |
| Non-developers | Cần dev để setup | Webflow, Squarespace |

---

## 8. Use Cases Phù Hợp

### 8.1. Recommended

| Use Case | Phù hợp | Ghi chú |
|----------|---------|---------|
| Marketing websites | ⭐ Excellent | Structured content + fast delivery |
| E-commerce | ⭐ Excellent | Product catalogs, flexible schemas |
| Documentation | ✅ Good | Versioning, structured docs |
| Multi-channel | ⭐ Excellent | Single source -> multiple outputs |
| Enterprise CMS | ⭐ Excellent | Collaboration, workflows |
| Mobile app backend | ✅ Good | API-first design |

### 8.2. Perfect Fit với Astro

```
+-----------------------------------------------------------+
|                   ASTRO + SANITY STACK                     |
|                                                            |
|   +-------------+                    +-------------+       |
|   |   Sanity    |     GROQ Query     |    Astro    |       |
|   |   Studio    | -----------------> |   Frontend  |       |
|   |   (CMS)     |                    |   (SSG/SSR) |       |
|   +-------------+                    +-------------+       |
|         |                                   |              |
|         v                                   v              |
|   +-------------+                    +-------------+       |
|   |  Content    |                    |   Vercel/   |       |
|   |   Lake      |                    |   Netlify   |       |
|   +-------------+                    +-------------+       |
|                                                            |
|   Benefits:                                                |
|   * Content editors dùng Studio                           |
|   * Developers dùng Astro                                 |
|   * Decoupled = independent deployment                    |
|   * Incremental builds với webhooks                       |
+-----------------------------------------------------------+
```

---

## 9. So Sánh Với Alternatives

### 9.1. Sanity vs Contentful

| Tiêu chí | Sanity | Contentful |
|----------|--------|------------|
| **Customization** | Unlimited (React) | Limited |
| **Query language** | GROQ (flexible) | GraphQL/REST |
| **Pricing** | Pay-per-use | Seat-based |
| **Real-time** | Built-in | Limited |
| **Self-hosting** | Studio only | No |
| **Learning curve** | Steeper | Gentler |
| **MCP Support** | Yes (Official) | No |

### 9.2. Sanity vs Strapi

| Tiêu chí | Sanity | Strapi |
|----------|--------|--------|
| **Hosting** | Cloud (managed) | Self-hosted |
| **Cost** | Pay-per-use | Free (+ hosting costs) |
| **Scalability** | Automatic | Manual |
| **Real-time** | Built-in | Plugin |
| **Customization** | React components | Admin panel |

### 9.3. Sanity vs WordPress

| Tiêu chí | Sanity | WordPress |
|----------|--------|-----------|
| **Architecture** | Headless | Monolithic (or headless) |
| **Content model** | Flexible | Post-based |
| **Performance** | CDN-first | Depends on hosting |
| **Developer experience** | Modern (TS/React) | PHP |
| **Ecosystem** | Growing | Massive |

---

## 10. Triển Khai

### 10.1. Quick Start

```bash
# Tạo Sanity project mới
npm create sanity@latest -- --template clean --typescript

# Di chuyển vào folder
cd my-sanity-project

# Chạy Studio locally
npm run dev

# Mở browser
# http://localhost:3333
```

### 10.2. Project Structure

```
my-sanity-studio/
+-- sanity.config.ts       # Main configuration
+-- sanity.cli.ts          # CLI configuration
+-- schemas/
|   +-- index.ts           # Schema exports
|   +-- post.ts            # Post document type
|   +-- author.ts          # Author document type
|   +-- blockContent.ts    # Portable Text config
+-- components/            # Custom React components
+-- plugins/               # Custom plugins
+-- static/                # Static assets
```

### 10.3. Tích Hợp Với Astro

```bash
# Trong Astro project
npm install @sanity/client @sanity/image-url
```

```typescript
// src/lib/sanity.ts
import { createClient } from '@sanity/client'

export const client = createClient({
  projectId: 'hwdzm0je',
  dataset: 'production',
  apiVersion: '2024-01-01',
  useCdn: true,
})

// Query data
const posts = await client.fetch(`
  *[_type == "post"] | order(publishedAt desc) {
    title,
    slug,
    mainImage,
    "author": author->name
  }
`)
```

```astro
---
// src/pages/blog/[slug].astro
import { client } from '../../lib/sanity'

export async function getStaticPaths() {
  const posts = await client.fetch(`*[_type == "post"]{ "slug": slug.current }`)
  return posts.map(post => ({ params: { slug: post.slug } }))
}

const { slug } = Astro.params
const post = await client.fetch(`*[_type == "post" && slug.current == $slug][0]`, { slug })
---

<article>
  <h1>{post.title}</h1>
  <!-- Render content -->
</article>
```

### 10.4. Deployment

| Component | Platform Options |
|-----------|------------------|
| **Sanity Studio** | Sanity.io hosting (free), Vercel, Netlify, Any static host |
| **Content Lake** | Sanity Cloud (managed) |
| **Frontend (Astro)** | Vercel, Netlify, Cloudflare Pages |

---

## 11. Best Practices

### 11.1. Schema Design

```typescript
// Good: Structured, reusable
defineField({
  name: 'seo',
  type: 'object',
  fields: [
    { name: 'title', type: 'string' },
    { name: 'description', type: 'text' },
    { name: 'image', type: 'image' }
  ]
})

// Avoid: Flat, repetitive
defineField({ name: 'seoTitle', type: 'string' })
defineField({ name: 'seoDescription', type: 'text' })
defineField({ name: 'seoImage', type: 'image' })
```

### 11.2. Query Optimization

```groq
// Good: Select only needed fields
*[_type == "post"][0...10] {
  title,
  "slug": slug.current,
  "imageUrl": mainImage.asset->url
}

// Avoid: Fetching everything
*[_type == "post"]
```

### 11.3. Image Handling

```typescript
import imageUrlBuilder from '@sanity/image-url'

const builder = imageUrlBuilder(client)

// Generate optimized URL
const imageUrl = builder
  .image(post.mainImage)
  .width(800)
  .height(600)
  .format('webp')
  .url()
```

---

## 12. Kết Luận & Khuyến Nghị

### 12.1. Khi Nên Chọn Sanity

- Dự án cần content modeling linh hoạt
- Team có developers để customize
- Cần real-time collaboration
- Multi-channel publishing (web, mobile, etc.)
- Enterprise-level requirements
- Tích hợp với modern frontend (Astro, Next.js)
- Muốn sử dụng AI-powered workflows (MCP)

### 12.2. Khi Không Nên Chọn

- Budget rất hạn chế và traffic cao
- Team không có developer
- Chỉ cần simple blog
- Cần complete offline support

### 12.3. Đánh Giá Tổng Quan

| Tiêu chí | Điểm (1-5) |
|----------|------------|
| Flexibility | 5/5 |
| Developer Experience | 5/5 |
| Content Editor Experience | 4/5 |
| Performance | 5/5 |
| Pricing (value) | 3/5 |
| Learning Curve | 3/5 |
| Documentation | 4/5 |
| AI/MCP Integration | 5/5 |

### 12.4. Recommendation for Astro Stack

**Sanity + Astro** là combination tuyệt vời cho content-driven websites:
- **Sanity:** Powerful CMS với real-time editing
- **Astro:** Fast, content-optimized frontend
- **MCP:** AI-powered content management
- **Together:** Best of both worlds

---

## 13. Tài Liệu Tham Khảo

- [Sanity Documentation](https://www.sanity.io/docs)
- [GROQ Cheat Sheet](https://www.sanity.io/docs/query-cheat-sheet)
- [Sanity + Astro Guide](https://www.sanity.io/guides/sanity-astro-blog)
- [Content Lake](https://www.sanity.io/content-lake)
- [Sanity Exchange (Plugins)](https://www.sanity.io/exchange)
- [Sanity MCP Server](https://www.sanity.io/docs/ai/mcp-server)
- [Introducing Sanity MCP](https://www.sanity.io/blog/introducing-sanity-model-context-protocol-server)

---

*Document này được tạo cho mục đích nghiên cứu nội bộ. Vui lòng cập nhật thông tin khi có phiên bản mới.*
