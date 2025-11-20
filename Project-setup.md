## Installation

If you want to install your project locally to test it before deploying to Vercel, you can follow these steps:

### 1. **Clone the repository**

```bash
git clone https://github.com/v0idsh/pingthing.git
cd pingthing
```

### 2. **Install dependencies:**

```bash
# Using pnpm (recommended)
pnpm install
   
# Or using npm
npm install
   
# Or using yarn
yarn install
```

### 3. **Set up environment variables:**

Duplicate the [**.env.example**](https://github.com/v0idsh/pingthing/blob/main/.env.example) file with `cp .env.example .env.local` and populate it with your secrets.

You can find the location of each in the Wiki section corresponding to each platform: [**Discord Dev Portal**](https://github.com/v0idsh/pingthing/wiki/Discord-bot-setup#environment-variables), [**QStash**](https://github.com/v0idsh/pingthing/wiki/QStash-setup#environment-variables), and [**Supabase**](https://github.com/v0idsh/pingthing/wiki/Supabase-setup#environment-variables).

```dotenv
# Grab from the Discord Dev Portal
DISCORD_PUBLIC_KEY=
DISCORD_APP_ID=
DISCORD_BOT_TOKEN=
DISCORD_DEFAULT_TZ=Europe/Madrid # change to your default Timezone

# Web service URL and port for hosting on Render
SITE_URL=https://your-app-name.onrender.com
PORT=10000

# Grab from your QStash
QSTASH_URL=https://qstash.upstash.io
QSTASH_TOKEN=
QSTASH_CURRENT_SIGNING_KEY=
QSTASH_NEXT_SIGNING_KEY=

# Grab from the Supabase Project Settings
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=

# Create a strong password for your dashboard
ADMIN_PASSWORD=
```

### 4. **Register Discord commands:**

Register the Discord bots slash commands by running the following code before building and deploying. This is a one-time run you'll need to do in order to register the commands with Discord.
```bash
npx tsx scripts/setup.ts
```

### 5. **Run the development server:**
You can run the server locally to test it before deploying on Render or the hosting service of your choosing.
```bash
pnpm dev

# or
npm run dev

# or
yarn dev
```

> Open [**http://localhost:3000**](http://localhost:3000) with your browser to see the result.

