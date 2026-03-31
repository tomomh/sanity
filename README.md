# Technology Research: Sanity CMS

> **Researcher:** Tom
> **Last Updated:** 01/04/2026
> **Version:** 1.0

---

## 1. Overview

### 1.1. Definition

**Sanity** is a modern **Headless CMS** (Content Management System) providing a structured content management platform with real-time collaboration capabilities and API-first architecture.

### 1.2. Basic Information

| Attribute | Value |
|-----------|-------|
| **Type** | Headless CMS / Content Platform |
| **Company** | Sanity.io |
| **Pricing** | Free tier + Pay-as-you-go |
| **Website** | [sanity.io](https://www.sanity.io) |
| **Documentation** | [sanity.io/docs](https://www.sanity.io/docs) |
| **GitHub** | [sanity-io/sanity](https://github.com/sanity-io/sanity) |

### 1.3. What is Headless CMS?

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

| Attribute | Value |
|-----------|-------|
| **Project ID** | `hwdzm0je` |
| **Organization ID** | `orPwvaOha` |
| **Dataset** | `production` |
| **Studio URL** | `https://hwdzm0je.sanity.studio` |
| **Local Path** | `D:\Github\sanity` |

### 2.1. How to Run Demo

```bash
# Clone repository
cd D:\Github\sanity

# Install dependencies
npm install

# Run Studio locally
npm run dev

# Open browser
# http://localhost:3333
```

### 2.2. Access Studio Online

- **Sanity Manage:** https://www.sanity.io/manage/project/hwdzm0je
- **Studio:** https://hwdzm0je.sanity.studio

---

## 3. MCP Server (Model Context Protocol)

### 3.1. What is MCP?

**MCP (Model Context Protocol)** allows AI Agents like Claude and Cursor to interact directly with Sanity projects through natural language.

### 3.2. MCP Features

| Feature | Description |
|---------|-------------|
| **GROQ Queries** | Execute queries directly from AI |
| **Schema Awareness** | AI understands content structure |
| **Document Management** | Create, edit, delete documents |
| **Release Management** | Manage content releases |
| **Semantic Search** | Search by meaning |

### 3.3. Setup MCP for Claude Code

```bash
# Add MCP server to Claude Code
claude mcp add Sanity -t http https://mcp.sanity.io --scope user
```

### 3.4. Setup MCP for Cursor/VS Code

```json
// .cursor/mcp.json or VS Code settings
{
  "mcpServers": {
    "sanity": {
      "url": "https://mcp.sanity.io"
    }
  }
}
```

### 3.5. How to Use

After setup, you can ask AI to:
- "Query all blog posts from Sanity"
- "Create a new author document"
- "Update the title of post XYZ"
- "Show me the schema for the post type"

---

## 4. Architecture

### 4.1. Architecture Overview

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

**Content Lake** is the core of Sanity - a cloud-hosted, real-time datastore.

| Feature | Description |
|---------|-------------|
| **Document-based** | Stores JSON documents, not HTML blobs |
| **Schema-flexible** | Schema defined in Studio, not database constraints |
| **Real-time** | Sync changes instantly across all clients |
| **Globally cached** | CDN-backed for performance |
| **Referential integrity** | Automatic reference management between documents |

### 4.3. GROQ Query Language

**GROQ** (Graph-Relational Object Queries) - Sanity's proprietary query language.

```groq
// Get all blog posts with author info
*[_type == "post"] {
  title,
  slug,
  publishedAt,
  "author": author->{ name, image },
  "categories": categories[]->{ title }
}

// Filter and sort
*[_type == "post" && publishedAt < now()] | order(publishedAt desc) [0...10] {
  title,
  excerpt,
  "imageUrl": mainImage.asset->url
}
```

**GROQ vs GraphQL vs REST comparison:**

| Criteria | GROQ | GraphQL | REST |
|----------|------|---------|------|
| Learning curve | Medium | High | Low |
| Flexibility | Very high | High | Low |
| Overfetching | No | No | Yes |
| Schema required | No | Yes | No |
| Joins/References | Built-in (`->`) | Requires resolvers | Manual |

---

## 5. Main Components

### 5.1. Sanity Studio

**Sanity Studio** is the React-based application for managing content.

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

**Features:**
- **Customizable:** Fully customizable with React
- **Self-hosted or Cloud:** Deploy anywhere
- **Real-time:** Multiple users can edit simultaneously
- **TypeScript support:** Full type safety

### 5.2. Schema Definition

Schemas define content structure:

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

**Portable Text** is Sanity's rich text format - structured data instead of HTML.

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

**Advantages:**
- Render to any format (HTML, React, Markdown, etc.)
- Embed custom components
- Type-safe and portable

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

## 6. Strengths

### 6.1. Developer Experience

| Feature | Benefit |
|---------|---------|
| **TypeScript-first** | Full type safety from schema to frontend |
| **Real-time APIs** | Live preview, instant updates |
| **Flexible queries** | GROQ allows querying exactly the data needed |
| **Local development** | Studio runs locally, connects to cloud data |
| **MCP Integration** | AI-powered content management |

### 6.2. Content Modeling

- **Structured content:** JSON instead of HTML blobs
- **References:** Easily link documents together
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
|   * Presence indicators (who is online)                   |
|   * Live cursors                                           |
|   * Automatic conflict resolution                         |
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

## 7. Weaknesses

### 7.1. Learning Curve

| Aspect | Difficulty | Notes |
|--------|------------|-------|
| Basic usage | Easy | Quick Studio setup |
| GROQ mastery | Medium | Syntax differs from SQL/GraphQL |
| Advanced customization | Hard | Requires React knowledge |
| Portable Text rendering | Medium | Needs custom components |

### 7.2. Pricing Concerns

| Tier | Limitations |
|------|-------------|
| **Free** | 100K API requests/month, 10GB bandwidth |
| **Growth** | Pay-per-use, can be costly with high traffic |
| **Enterprise** | Custom pricing |

**Cost factors:**
- API requests (reads + writes)
- Bandwidth
- Asset storage
- Dataset size

### 7.3. Vendor Lock-in

- **GROQ:** Proprietary query language
- **Portable Text:** Needs conversion if migrating
- **Content Lake:** Data export possible but not trivial

### 7.4. Not Suitable For

| Use Case | Reason | Alternative |
|----------|--------|-------------|
| Simple blogs | Overkill for basic needs | WordPress, Ghost |
| Tight budget | Costs scale with usage | Strapi (self-hosted) |
| Offline-first | Requires internet | Local CMS |
| Non-developers | Needs dev to setup | Webflow, Squarespace |

---

## 8. Suitable Use Cases

### 8.1. Recommended

| Use Case | Suitability | Notes |
|----------|-------------|-------|
| Marketing websites | Excellent | Structured content + fast delivery |
| E-commerce | Excellent | Product catalogs, flexible schemas |
| Documentation | Good | Versioning, structured docs |
| Multi-channel | Excellent | Single source -> multiple outputs |
| Enterprise CMS | Excellent | Collaboration, workflows |
| Mobile app backend | Good | API-first design |

### 8.2. Perfect Fit with Astro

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
|   * Content editors use Studio                            |
|   * Developers use Astro                                  |
|   * Decoupled = independent deployment                    |
|   * Incremental builds with webhooks                      |
+-----------------------------------------------------------+
```

---

## 9. Comparison with Alternatives

### 9.1. Sanity vs Contentful

| Criteria | Sanity | Contentful |
|----------|--------|------------|
| **Customization** | Unlimited (React) | Limited |
| **Query language** | GROQ (flexible) | GraphQL/REST |
| **Pricing** | Pay-per-use | Seat-based |
| **Real-time** | Built-in | Limited |
| **Self-hosting** | Studio only | No |
| **Learning curve** | Steeper | Gentler |
| **MCP Support** | Yes (Official) | No |

### 9.2. Sanity vs Strapi

| Criteria | Sanity | Strapi |
|----------|--------|--------|
| **Hosting** | Cloud (managed) | Self-hosted |
| **Cost** | Pay-per-use | Free (+ hosting costs) |
| **Scalability** | Automatic | Manual |
| **Real-time** | Built-in | Plugin |
| **Customization** | React components | Admin panel |

### 9.3. Sanity vs WordPress

| Criteria | Sanity | WordPress |
|----------|--------|-----------|
| **Architecture** | Headless | Monolithic (or headless) |
| **Content model** | Flexible | Post-based |
| **Performance** | CDN-first | Depends on hosting |
| **Developer experience** | Modern (TS/React) | PHP |
| **Ecosystem** | Growing | Massive |

---

## 10. Deployment

### 10.1. Quick Start

```bash
# Create new Sanity project
npm create sanity@latest -- --template clean --typescript

# Navigate to folder
cd my-sanity-project

# Run Studio locally
npm run dev

# Open browser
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

### 10.3. Integration with Astro

```bash
# In Astro project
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

## 12. Conclusion & Recommendations

### 12.1. When to Choose Sanity

- Project needs flexible content modeling
- Team has developers to customize
- Real-time collaboration needed
- Multi-channel publishing (web, mobile, etc.)
- Enterprise-level requirements
- Integration with modern frontend (Astro, Next.js)
- Want to use AI-powered workflows (MCP)

### 12.2. When Not to Choose

- Very limited budget with high traffic
- Team has no developer
- Only need a simple blog
- Need complete offline support

### 12.3. Overall Rating

| Criteria | Score (1-5) |
|----------|-------------|
| Flexibility | 5/5 |
| Developer Experience | 5/5 |
| Content Editor Experience | 4/5 |
| Performance | 5/5 |
| Pricing (value) | 3/5 |
| Learning Curve | 3/5 |
| Documentation | 4/5 |
| AI/MCP Integration | 5/5 |

### 12.4. Recommendation for Astro Stack

**Sanity + Astro** is an excellent combination for content-driven websites:
- **Sanity:** Powerful CMS with real-time editing
- **Astro:** Fast, content-optimized frontend
- **MCP:** AI-powered content management
- **Together:** Best of both worlds

---

## 13. References

- [Sanity Documentation](https://www.sanity.io/docs)
- [GROQ Cheat Sheet](https://www.sanity.io/docs/query-cheat-sheet)
- [Sanity + Astro Guide](https://www.sanity.io/guides/sanity-astro-blog)
- [Content Lake](https://www.sanity.io/content-lake)
- [Sanity Exchange (Plugins)](https://www.sanity.io/exchange)
- [Sanity MCP Server](https://www.sanity.io/docs/ai/mcp-server)
- [Introducing Sanity MCP](https://www.sanity.io/blog/introducing-sanity-model-context-protocol-server)

---

*This document was created for internal research purposes. Please update information when new versions are released.*
