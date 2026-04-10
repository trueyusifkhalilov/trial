# ReplyAI — Tam Layihə Kodu

> Claude Code ilə açmaq üçün: `claude` → bu faylı context kimi əlavə et

## Layihə strukturu

```
replyai/
├── backend/
│   ├── src/
│   │   ├── index.js
│   │   ├── middleware/auth.js
│   │   ├── services/ai.js
│   │   └── routes/
│   │       ├── auth.js
│   │       ├── chatbot.js
│   │       ├── companies.js
│   │       ├── messages.js
│   │       ├── sources.js
│   │       ├── platforms.js
│   │       ├── webhooks.js
│   │       └── superadmin.js
│   ├── prisma/schema.prisma
│   ├── package.json
│   └── .env.example
└── frontend/
    ├── src/lib/api.js
    ├── package.json
    └── .env.example
```

---

## backend/package.json

```json
{
  "name": "replyai-backend",
  "version": "1.0.0",
  "type": "commonjs",
  "scripts": {
    "dev": "nodemon src/index.js",
    "start": "node src/index.js",
    "db:migrate": "npx prisma migrate dev",
    "db:generate": "npx prisma generate",
    "db:seed": "node src/seed.js"
  },
  "dependencies": {
    "@anthropic-ai/sdk": "^0.27.0",
    "@prisma/client": "^5.14.0",
    "bcryptjs": "^2.4.3",
    "cors": "^2.8.5",
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "jsonwebtoken": "^9.0.2",
    "multer": "^1.4.5-lts.1",
    "openai": "^4.52.0",
    "axios": "^1.7.2"
  },
  "devDependencies": {
    "nodemon": "^3.1.4",
    "prisma": "^5.14.0"
  }
}
```

---

## backend/.env.example

```env
DATABASE_URL="postgresql://user:password@localhost:5432/replyai"
JWT_SECRET="your-super-secret-jwt-key-change-this"
ANTHROPIC_API_KEY="sk-ant-..."
OPENAI_API_KEY="sk-..."
SUPER_ADMIN_EMAIL="superadmin@replyai.az"
SUPER_ADMIN_PASSWORD="change-this-password"
WEBHOOK_VERIFY_TOKEN="your-webhook-verify-token"
FRONTEND_URL="https://yourdomain.com"
PORT=4000
```

---

## backend/prisma/schema.prisma

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model Company {
  id          String   @id @default(cuid())
  name        String
  email       String   @unique
  password    String
  plan        String   @default("starter")
  aiEngine    String   @default("claude")
  isActive    Boolean  @default(true)
  createdAt   DateTime @default(now())

  profile     CompanyProfile?
  messages    Message[]
  faqs        FAQ[]
  sources     Source[]
  users       User[]
  platforms   PlatformConnection[]
}

model CompanyProfile {
  id              String  @id @default(cuid())
  companyId       String  @unique
  company         Company @relation(fields: [companyId], references: [id])

  tone            String  @default("friendly")
  useEmoji        Boolean @default(true)
  signOff         String  @default("")
  workHours       String  @default("B.e-Cüm: 09:00-18:00")
  defaultLanguage String  @default("az")
  systemPrompt    String  @default("")
  escEmail        String  @default("")
  escWhatsapp     String  @default("")
  escWebhookUrl   String  @default("")
  autoReply       Boolean @default(true)
  autoEscalate    Boolean @default(true)
}

model User {
  id        String   @id @default(cuid())
  companyId String
  company   Company  @relation(fields: [companyId], references: [id])
  email     String
  password  String
  role      String   @default("agent")
  name      String
  createdAt DateTime @default(now())
}

model Message {
  id             String   @id @default(cuid())
  companyId      String
  company        Company  @relation(fields: [companyId], references: [id])

  platform       String
  externalId     String?
  senderName     String?
  senderId       String?
  text           String
  intent         String?
  intentConf     String?
  language       String   @default("az")
  aiReply        String?
  status         String   @default("pending")
  escalated      Boolean  @default(false)
  deliveryStatus String?

  createdAt      DateTime @default(now())
}

model FAQ {
  id        String  @id @default(cuid())
  companyId String
  company   Company @relation(fields: [companyId], references: [id])
  question  String
  answer    String
  tags      String  @default("")
}

model Source {
  id        String  @id @default(cuid())
  companyId String
  company   Company @relation(fields: [companyId], references: [id])
  type      String
  label     String
  content   String  @default("")
  createdAt DateTime @default(now())
}

model PlatformConnection {
  id          String  @id @default(cuid())
  companyId   String
  company     Company @relation(fields: [companyId], references: [id])
  platform    String
  accessToken String  @default("")
  pageId      String  @default("")
  isActive    Boolean @default(false)
}

model SystemConfig {
  id    String @id @default(cuid())
  key   String @unique
  value String
}
```

---

## backend/src/index.js

```js
require('dotenv').config();
const express = require('express');
const cors = require('cors');

const authRoutes = require('./routes/auth');
const companyRoutes = require('./routes/companies');
const messageRoutes = require('./routes/messages');
const chatbotRoutes = require('./routes/chatbot');
const sourceRoutes = require('./routes/sources');
const platformRoutes = require('./routes/platforms');
const webhookRoutes = require('./routes/webhooks');
const adminRoutes = require('./routes/superadmin');

const app = express();

app.use(cors({ origin: process.env.FRONTEND_URL || '*' }));
app.use(express.json());
app.use('/uploads', express.static('uploads'));

app.use('/api/auth', authRoutes);
app.use('/api/companies', companyRoutes);
app.use('/api/messages', messageRoutes);
app.use('/api/chatbot', chatbotRoutes);
app.use('/api/sources', sourceRoutes);
app.use('/api/platforms', platformRoutes);
app.use('/api/admin', adminRoutes);
app.use('/webhook', webhookRoutes);

app.get('/health', (req, res) => res.json({ status: 'ok' }));

const PORT = process.env.PORT || 4000;
app.listen(PORT, () => console.log(`ReplyAI backend running on port ${PORT}`));
```

---

## backend/src/middleware/auth.js

```js
const jwt = require('jsonwebtoken');

function authMiddleware(req, res, next) {
  const token = req.headers.authorization?.split(' ')[1];
  if (!token) return res.status(401).json({ error: 'Token yoxdur' });
  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET);
    next();
  } catch {
    res.status(401).json({ error: 'Token etibarsızdır' });
  }
}

function superAdminMiddleware(req, res, next) {
  authMiddleware(req, res, () => {
    if (req.user.role !== 'superadmin') return res.status(403).json({ error: 'İcazə yoxdur' });
    next();
  });
}

module.exports = { authMiddleware, superAdminMiddleware };
```

---

## backend/src/services/ai.js

```js
const Anthropic = require('@anthropic-ai/sdk');
const OpenAI = require('openai');
const { PrismaClient } = require('@prisma/client');
const prisma = new PrismaClient();

async function getSystemKeys() {
  const [claudeKey, openaiKey] = await Promise.all([
    prisma.systemConfig.findUnique({ where: { key: 'ANTHROPIC_API_KEY' } }),
    prisma.systemConfig.findUnique({ where: { key: 'OPENAI_API_KEY' } }),
  ]);
  return {
    anthropic: claudeKey?.value || process.env.ANTHROPIC_API_KEY,
    openai: openaiKey?.value || process.env.OPENAI_API_KEY,
  };
}

async function classifyMessage(text) {
  const intents = {
    faq: ['qiymət', 'nədir', 'var', 'çatdırılır', 'necə', 'harada', 'zəmanət', 'price', 'how', 'what', 'цена', 'как'],
    complaint: ['gəlmədi', 'xarab', 'problem', 'şikayət', 'pis', 'yanlış', "didn't", 'broken', 'wrong', 'не пришёл'],
    lead: ['almaq', 'sifariş', 'istəyirəm', 'buy', 'order', 'want', 'купить', 'заказать'],
    booking: ['rezerv', 'görüş', 'vaxt', 'book', 'appointment', 'записаться'],
    greeting: ['salam', 'hello', 'hi', 'привет', 'hey'],
  };
  const lower = text.toLowerCase();
  for (const [cat, words] of Object.entries(intents)) {
    if (words.some(w => lower.includes(w))) {
      return { category: cat, confidence: 'high', language: detectLang(lower) };
    }
  }
  return { category: 'unclear', confidence: 'low', language: detectLang(lower) };
}

function detectLang(text) {
  if (/[а-яё]/i.test(text)) return 'ru';
  if (/[əğışüöçÇŞİÖÜĞƏ]/i.test(text)) return 'az';
  return 'en';
}

async function generateReply({ text, classification, profile, faqs, company }) {
  const faqText = faqs.map(f => `S: ${f.question}\nC: ${f.answer}`).join('\n');
  const systemPrompt = `${profile.systemPrompt || `Sən ${company.name} şirkətinin AI müştəri xidməti assistanısan.`}

Ton: ${profile.tone === 'friendly' ? 'Dostcasına, isti' : profile.tone === 'formal' ? 'Rəsmi, peşəkar' : 'Qeyri-rəsmi, rahat'}
Emoji: ${profile.useEmoji ? 'Az miqdarda emoji istifadə et' : 'Emoji istifadə etmə'}
İmza: "${profile.signOff}" - hər cavabın sonuna əlavə et
Dil: Müştərinin dilində cavab ver (az/ru/en)
İş saatları: ${profile.workHours}

FAQ Bazası:
${faqText || 'Ümumi məlumat ver, uydurmaq olmaz.'}

Qısa (2-4 cümlə), dəqiq, mehriban cavab ver.`;

  const keys = await getSystemKeys();

  if (company.aiEngine === 'claude') {
    const anthropic = new Anthropic({ apiKey: keys.anthropic });
    const response = await anthropic.messages.create({
      model: 'claude-sonnet-4-6',
      max_tokens: 500,
      system: systemPrompt,
      messages: [{ role: 'user', content: text }]
    });
    return response.content[0].text;
  } else {
    const openai = new OpenAI({ apiKey: keys.openai });
    const response = await openai.chat.completions.create({
      model: 'gpt-4o',
      max_tokens: 500,
      messages: [
        { role: 'system', content: systemPrompt },
        { role: 'user', content: text }
      ]
    });
    return response.choices[0].message.content;
  }
}

async function shouldEscalate(classification, text, profile) {
  if (!profile.autoEscalate) return false;
  if (classification.category === 'complaint') return true;
  const legalWords = ['vəkil', 'məhkəmə', 'hüquq', 'lawyer', 'court', 'юрист', 'суд'];
  if (legalWords.some(w => text.toLowerCase().includes(w))) return true;
  return false;
}

async function sendEscalationWebhook({ profile, company, message, classification, autoReply }) {
  if (!profile.escWebhookUrl) return;
  try {
    await require('axios').post(profile.escWebhookUrl, {
      event: 'escalation',
      company: company.name,
      platform: message.platform,
      sender: message.senderName,
      text: message.text,
      classification,
      autoReplySent: !!autoReply,
      autoReplyText: autoReply,
      timestamp: new Date().toISOString()
    });
  } catch (e) {
    console.error('Webhook error:', e.message);
  }
}

module.exports = { classifyMessage, generateReply, shouldEscalate, sendEscalationWebhook };
```

---

## backend/src/routes/auth.js

```js
const router = require('express').Router();
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');
const { PrismaClient } = require('@prisma/client');
const prisma = new PrismaClient();

// Şirkət qeydiyyatı
router.post('/register', async (req, res) => {
  try {
    const { name, email, password, aiEngine } = req.body;
    const existing = await prisma.company.findUnique({ where: { email } });
    if (existing) return res.status(400).json({ error: 'Bu e-poçt artıq mövcuddur' });

    const hashed = await bcrypt.hash(password, 10);
    const company = await prisma.company.create({
      data: {
        name, email, password: hashed,
        aiEngine: aiEngine || 'claude',
        profile: {
          create: {
            signOff: `${name} komandası`,
            systemPrompt: `Sən ${name} şirkətinin AI müştəri xidməti assistanısan. Müştərilərə kömək et.`
          }
        }
      }
    });

    const token = jwt.sign(
      { companyId: company.id, role: 'admin', name: company.name },
      process.env.JWT_SECRET, { expiresIn: '7d' }
    );
    res.json({ token, company: { id: company.id, name: company.name, email: company.email } });
  } catch (e) {
    res.status(500).json({ error: e.message });
  }
});

// Giriş
router.post('/login', async (req, res) => {
  try {
    const { email, password } = req.body;

    // Super admin
    if (email === process.env.SUPER_ADMIN_EMAIL && password === process.env.SUPER_ADMIN_PASSWORD) {
      const token = jwt.sign({ role: 'superadmin' }, process.env.JWT_SECRET, { expiresIn: '7d' });
      return res.json({ token, role: 'superadmin' });
    }

    const company = await prisma.company.findUnique({ where: { email } });
    if (!company) return res.status(400).json({ error: 'E-poçt və ya şifrə yanlışdır' });

    const valid = await bcrypt.compare(password, company.password);
    if (!valid) return res.status(400).json({ error: 'E-poçt və ya şifrə yanlışdır' });

    if (!company.isActive) return res.status(403).json({ error: 'Hesabınız deaktivdir' });

    const token = jwt.sign(
      { companyId: company.id, role: 'admin', name: company.name },
      process.env.JWT_SECRET, { expiresIn: '7d' }
    );
    res.json({ token, role: 'admin', company: { id: company.id, name: company.name, aiEngine: company.aiEngine } });
  } catch (e) {
    res.status(500).json({ error: e.message });
  }
});

module.exports = router;
```

---

## backend/src/routes/chatbot.js

```js
const router = require('express').Router();
const { PrismaClient } = require('@prisma/client');
const { authMiddleware } = require('../middleware/auth');
const { classifyMessage, generateReply, shouldEscalate, sendEscalationWebhook } = require('../services/ai');

const prisma = new PrismaClient();

// Ana pipeline endpointi — widget və admin test üçün
router.post('/chat', authMiddleware, async (req, res) => {
  const { text, platform = 'web', senderName = 'Müştəri' } = req.body;
  const companyId = req.user.companyId;

  try {
    const [company, profile, faqs] = await Promise.all([
      prisma.company.findUnique({ where: { id: companyId } }),
      prisma.companyProfile.findUnique({ where: { companyId } }),
      prisma.fAQ.findMany({ where: { companyId } }),
    ]);

    const classification = await classifyMessage(text);
    const escalate = await shouldEscalate(classification, text, profile);

    let aiReply = null;
    if (classification.category !== 'spam') {
      aiReply = await generateReply({ text, classification, profile, faqs, company });
    }

    const message = await prisma.message.create({
      data: {
        companyId, platform, text, senderName,
        intent: classification.category,
        intentConf: classification.confidence,
        language: classification.language,
        aiReply,
        escalated: escalate,
        status: escalate ? 'escalated' : 'replied'
      }
    });

    if (escalate) {
      await sendEscalationWebhook({ profile, company, message, classification, autoReply: aiReply });
    }

    res.json({
      messageId: message.id,
      classification,
      aiReply,
      escalated: escalate,
      pipeline: {
        connector: 'done',
        classifier: classification.category,
        context: company.name,
        generator: company.aiEngine,
        delivery: 'done'
      }
    });
  } catch (e) {
    res.status(500).json({ error: e.message });
  }
});

// Public widget endpoint
router.post('/widget/:companyId', async (req, res) => {
  const { text, senderName = 'Widget müştəri' } = req.body;
  const { companyId } = req.params;

  try {
    const [company, profile, faqs] = await Promise.all([
      prisma.company.findUnique({ where: { id: companyId } }),
      prisma.companyProfile.findUnique({ where: { companyId } }),
      prisma.fAQ.findMany({ where: { companyId } }),
    ]);

    if (!company || !company.isActive) return res.status(404).json({ error: 'Şirkət tapılmadı' });

    const classification = await classifyMessage(text);
    const escalate = await shouldEscalate(classification, text, profile);
    const aiReply = classification.category !== 'spam'
      ? await generateReply({ text, classification, profile, faqs, company })
      : null;

    await prisma.message.create({
      data: {
        companyId, platform: 'widget', text, senderName,
        intent: classification.category,
        intentConf: classification.confidence,
        language: classification.language,
        aiReply, escalated: escalate,
        status: escalate ? 'escalated' : 'replied'
      }
    });

    res.json({ reply: aiReply, escalated: escalate });
  } catch (e) {
    res.status(500).json({ error: e.message });
  }
});

module.exports = router;
```

---

## backend/src/routes/companies.js

```js
const router = require('express').Router();
const { PrismaClient } = require('@prisma/client');
const { authMiddleware } = require('../middleware/auth');
const prisma = new PrismaClient();

router.get('/profile', authMiddleware, async (req, res) => {
  const profile = await prisma.companyProfile.findUnique({ where: { companyId: req.user.companyId } });
  const company = await prisma.company.findUnique({ where: { id: req.user.companyId } });
  res.json({ ...company, profile });
});

router.put('/profile', authMiddleware, async (req, res) => {
  const { name, aiEngine, tone, useEmoji, signOff, workHours, systemPrompt, escEmail, escWhatsapp, escWebhookUrl, autoReply, autoEscalate } = req.body;
  await prisma.company.update({ where: { id: req.user.companyId }, data: { name, aiEngine } });
  const profile = await prisma.companyProfile.update({
    where: { companyId: req.user.companyId },
    data: { tone, useEmoji, signOff, workHours, systemPrompt, escEmail, escWhatsapp, escWebhookUrl, autoReply, autoEscalate }
  });
  res.json(profile);
});

router.get('/analytics', authMiddleware, async (req, res) => {
  const companyId = req.user.companyId;
  const [total, replied, escalated] = await Promise.all([
    prisma.message.count({ where: { companyId } }),
    prisma.message.count({ where: { companyId, status: 'replied' } }),
    prisma.message.count({ where: { companyId, escalated: true } }),
  ]);
  const byIntent = await prisma.message.groupBy({ by: ['intent'], where: { companyId }, _count: true });
  res.json({ total, replied, escalated, autoRate: total ? Math.round((replied / total) * 100) : 0, byIntent });
});

module.exports = router;
```

---

## backend/src/routes/messages.js

```js
const router = require('express').Router();
const { PrismaClient } = require('@prisma/client');
const { authMiddleware } = require('../middleware/auth');
const prisma = new PrismaClient();

router.get('/', authMiddleware, async (req, res) => {
  const messages = await prisma.message.findMany({
    where: { companyId: req.user.companyId },
    orderBy: { createdAt: 'desc' },
    take: 50
  });
  res.json(messages);
});

router.put('/:id/send', authMiddleware, async (req, res) => {
  const msg = await prisma.message.update({
    where: { id: req.params.id },
    data: { status: 'sent', deliveryStatus: 'sent' }
  });
  res.json(msg);
});

router.put('/:id/reply', authMiddleware, async (req, res) => {
  const msg = await prisma.message.update({
    where: { id: req.params.id },
    data: { aiReply: req.body.reply }
  });
  res.json(msg);
});

module.exports = router;
```

---

## backend/src/routes/sources.js

```js
const router = require('express').Router();
const { PrismaClient } = require('@prisma/client');
const { authMiddleware } = require('../middleware/auth');
const prisma = new PrismaClient();

router.get('/', authMiddleware, async (req, res) => {
  const [faqs, sources] = await Promise.all([
    prisma.fAQ.findMany({ where: { companyId: req.user.companyId } }),
    prisma.source.findMany({ where: { companyId: req.user.companyId } }),
  ]);
  res.json({ faqs, sources });
});

router.post('/faq', authMiddleware, async (req, res) => {
  const faq = await prisma.fAQ.create({
    data: { companyId: req.user.companyId, question: req.body.question, answer: req.body.answer, tags: req.body.tags || '' }
  });
  res.json(faq);
});

router.put('/faq/:id', authMiddleware, async (req, res) => {
  const faq = await prisma.fAQ.update({ where: { id: req.params.id }, data: req.body });
  res.json(faq);
});

router.delete('/faq/:id', authMiddleware, async (req, res) => {
  await prisma.fAQ.delete({ where: { id: req.params.id } });
  res.json({ ok: true });
});

router.post('/url', authMiddleware, async (req, res) => {
  const source = await prisma.source.create({
    data: { companyId: req.user.companyId, type: 'url', label: req.body.url, content: req.body.url }
  });
  res.json(source);
});

router.delete('/:id', authMiddleware, async (req, res) => {
  await prisma.source.delete({ where: { id: req.params.id } });
  res.json({ ok: true });
});

module.exports = router;
```

---

## backend/src/routes/platforms.js

```js
const router = require('express').Router();
const { PrismaClient } = require('@prisma/client');
const { authMiddleware } = require('../middleware/auth');
const prisma = new PrismaClient();

router.get('/', authMiddleware, async (req, res) => {
  const platforms = await prisma.platformConnection.findMany({ where: { companyId: req.user.companyId } });
  res.json(platforms);
});

router.post('/', authMiddleware, async (req, res) => {
  const existing = await prisma.platformConnection.findFirst({
    where: { companyId: req.user.companyId, platform: req.body.platform }
  });
  const data = { companyId: req.user.companyId, ...req.body };
  const conn = existing
    ? await prisma.platformConnection.update({ where: { id: existing.id }, data })
    : await prisma.platformConnection.create({ data });
  res.json(conn);
});

module.exports = router;
```

---

## backend/src/routes/webhooks.js

```js
const router = require('express').Router();
const { PrismaClient } = require('@prisma/client');
const { classifyMessage, generateReply, shouldEscalate, sendEscalationWebhook } = require('../services/ai');
const prisma = new PrismaClient();

async function processPlatformMessage({ companyId, platform, text, senderName, senderId }) {
  const [company, profile, faqs] = await Promise.all([
    prisma.company.findUnique({ where: { id: companyId } }),
    prisma.companyProfile.findUnique({ where: { companyId } }),
    prisma.fAQ.findMany({ where: { companyId } }),
  ]);
  if (!company) return null;

  const classification = await classifyMessage(text);
  const escalate = await shouldEscalate(classification, text, profile);
  const aiReply = profile.autoReply && classification.category !== 'spam'
    ? await generateReply({ text, classification, profile, faqs, company })
    : null;

  const message = await prisma.message.create({
    data: {
      companyId, platform, text, senderName, senderId,
      intent: classification.category,
      intentConf: classification.confidence,
      language: classification.language,
      aiReply, escalated: escalate,
      status: aiReply ? 'replied' : 'pending'
    }
  });

  if (escalate) await sendEscalationWebhook({ profile, company, message, classification, autoReply: aiReply });
  return { aiReply, classification, escalate };
}

// WhatsApp webhook verification
router.get('/whatsapp/:companyId', (req, res) => {
  const token = req.query['hub.verify_token'];
  if (token === process.env.WEBHOOK_VERIFY_TOKEN) {
    res.send(req.query['hub.challenge']);
  } else {
    res.sendStatus(403);
  }
});

// WhatsApp incoming messages
router.post('/whatsapp/:companyId', async (req, res) => {
  res.sendStatus(200);
  try {
    const companyId = req.params.companyId;
    const value = req.body?.entry?.[0]?.changes?.[0]?.value;
    if (!value?.messages?.[0]) return;
    const msg = value.messages[0];
    const contact = value.contacts?.[0];
    if (msg.type !== 'text') return;

    await processPlatformMessage({
      companyId, platform: 'whatsapp',
      text: msg.text.body,
      senderName: contact?.profile?.name || msg.from,
      senderId: msg.from
    });
  } catch (e) {
    console.error('WhatsApp webhook error:', e.message);
  }
});

// Instagram/Facebook webhook
router.get('/meta/:companyId', (req, res) => {
  const token = req.query['hub.verify_token'];
  if (token === process.env.WEBHOOK_VERIFY_TOKEN) {
    res.send(req.query['hub.challenge']);
  } else {
    res.sendStatus(403);
  }
});

router.post('/meta/:companyId', async (req, res) => {
  res.sendStatus(200);
  try {
    const companyId = req.params.companyId;
    const messaging = req.body?.entry?.[0]?.messaging?.[0];
    if (!messaging?.message?.text) return;

    await processPlatformMessage({
      companyId,
      platform: req.body.object === 'instagram' ? 'instagram' : 'facebook',
      text: messaging.message.text,
      senderName: messaging.sender?.id,
      senderId: messaging.sender?.id
    });
  } catch (e) {
    console.error('Meta webhook error:', e.message);
  }
});

module.exports = router;
```

---

## backend/src/routes/superadmin.js

```js
const router = require('express').Router();
const { PrismaClient } = require('@prisma/client');
const { superAdminMiddleware } = require('../middleware/auth');
const prisma = new PrismaClient();

router.get('/companies', superAdminMiddleware, async (req, res) => {
  const companies = await prisma.company.findMany({
    include: { profile: true, _count: { select: { messages: true } } }
  });
  res.json(companies);
});

router.put('/companies/:id', superAdminMiddleware, async (req, res) => {
  const company = await prisma.company.update({ where: { id: req.params.id }, data: req.body });
  res.json(company);
});

router.delete('/companies/:id', superAdminMiddleware, async (req, res) => {
  await prisma.company.delete({ where: { id: req.params.id } });
  res.json({ ok: true });
});

router.get('/stats', superAdminMiddleware, async (req, res) => {
  const [companies, messages, escalated] = await Promise.all([
    prisma.company.count(),
    prisma.message.count(),
    prisma.message.count({ where: { escalated: true } }),
  ]);
  res.json({ companies, messages, escalated });
});

router.get('/config', superAdminMiddleware, async (req, res) => {
  const configs = await prisma.systemConfig.findMany();
  res.json(Object.fromEntries(configs.map(c => [c.key, c.value])));
});

router.put('/config', superAdminMiddleware, async (req, res) => {
  for (const [key, value] of Object.entries(req.body)) {
    await prisma.systemConfig.upsert({ where: { key }, update: { value }, create: { key, value } });
  }
  res.json({ ok: true });
});

module.exports = router;
```

---

## frontend/package.json

```json
{
  "name": "replyai-frontend",
  "version": "1.0.0",
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "next": "^14.2.5",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "axios": "^1.7.2",
    "js-cookie": "^3.0.5"
  }
}
```

---

## frontend/.env.example

```env
NEXT_PUBLIC_API_URL=http://localhost:4000/api
```

---

## frontend/src/lib/api.js

```js
import axios from 'axios';
import Cookies from 'js-cookie';

const API = axios.create({ baseURL: process.env.NEXT_PUBLIC_API_URL || 'http://localhost:4000/api' });

API.interceptors.request.use(cfg => {
  const token = Cookies.get('token');
  if (token) cfg.headers.Authorization = `Bearer ${token}`;
  return cfg;
});

export const auth = {
  login: (d) => API.post('/auth/login', d),
  register: (d) => API.post('/auth/register', d),
};

export const company = {
  getProfile: () => API.get('/companies/profile'),
  updateProfile: (d) => API.put('/companies/profile', d),
  getAnalytics: () => API.get('/companies/analytics'),
};

export const messages = {
  list: () => API.get('/messages'),
  send: (id) => API.put(`/messages/${id}/send`),
  updateReply: (id, reply) => API.put(`/messages/${id}/reply`, { reply }),
};

export const chatbot = {
  chat: (text) => API.post('/chatbot/chat', { text }),
};

export const sources = {
  getAll: () => API.get('/sources'),
  addFaq: (d) => API.post('/sources/faq', d),
  deleteFaq: (id) => API.delete(`/sources/faq/${id}`),
  addUrl: (url) => API.post('/sources/url', { url }),
  deleteSource: (id) => API.delete(`/sources/${id}`),
};

export const platforms = {
  getAll: () => API.get('/platforms'),
  save: (d) => API.post('/platforms', d),
};

export const superadmin = {
  getCompanies: () => API.get('/admin/companies'),
  updateCompany: (id, d) => API.put(`/admin/companies/${id}`, d),
  deleteCompany: (id) => API.delete(`/admin/companies/${id}`),
  getStats: () => API.get('/admin/stats'),
  getConfig: () => API.get('/admin/config'),
  saveConfig: (d) => API.put('/admin/config', d),
};

export default API;
```

---

## Claude Code ilə başlamaq

```bash
# 1. Repo yarat və bu faylı əlavə et
mkdir replyai && cd replyai
# Bu faylı replyai/ içinə kopyala

# 2. Claude Code ilə aç
claude

# 3. Claude Code-a de:
# "Bu faylı oxu və layihəni qur: backend və frontend qovluqlarını yarat,
#  bütün faylları yerləşdir, npm install et, .env faylını yarat"
```

## Tövsiyə olunan Claude Code əmrləri

```
# Tam qurulum
"Layihəni qur, bütün faylları yarat və npm install et"

# Yeni xüsusiyyət
"Çatdırılma statusu izləmə sistemi əlavə et"

# Frontend səhifələri
"Next.js ilə login, dashboard, inbox, settings səhifələrini yarat"

# Test
"Backend üçün Jest testləri yaz"

# Deploy
"Railway üçün Dockerfile yarat"
```
