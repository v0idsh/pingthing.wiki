## Creating the bot

1. Go to the [**Discord Dev Portal**](https://discord.com/developers/applications) and login with your Discord account
2. Create `New Application` and give your app a name.

## General Information page

In this page, you can edit the App's name, description, tags and icon. This is how your App will appear when people try to add it to their servers, or in the App Store. Take note of the **Application ID** and the **Public Key** for your `.env` file.

<div align="center">
<a target="_blank" rel="noopener noreferrer" href="https://github.com/user-attachments/assets/1207f60e-7c96-4fcf-a20e-a3411380d53a">
<img alt="App ID and Public Key" width="500" src="https://github.com/user-attachments/assets/1207f60e-7c96-4fcf-a20e-a3411380d53a" />
</a>
</div>

> [!IMPORTANT]
> Whenever you first deploy on Vercel, you'll need to add your **Interactions Endpoint URL** to this page so your app and discord can communicate.

```ini
# You'll have your URL once you have deployed on Vercel for the first time.
# The link is your app link on Vercel + "/api/interactions"
# It will look something similar to this:
https://your-project-name.vercel.app/api/interactions
```
<div>
<img alt="Interactions Endpoint URL" src="https://github.com/user-attachments/assets/4766661a-8419-4fb9-bbc9-d3ca4d5d53b2" />
</div>

> *Check [→ Vercel → Update Discord Interactions Endpoint](https://github.com/v0idsh/pingthing/wiki/Vercel#update-discord-interactions-endpoint) for more*

## Bot page

Inside of the `Bot` tab you can change the main settings of your bot. Here you can change the bot name, and give it some drip. You can use the provided [**icon**](https://github.com/v0idsh/pingthing/blob/main/app/icon@500px.png) and [**banner**](https://github.com/v0idsh/pingthing/blob/main/app/banner@680x240.png) images inside of `./app`, or make your own with the dimensions specified by Discord.

> [!IMPORTANT]
> *Make sure to leave **Server Members Intent** and **Message Content Intent** unchecked!*

<div align="center">
<a target="_blank" rel="noopener noreferrer" href="https://github.com/user-attachments/assets/2930b2cb-7685-4424-a29d-6eb53abb6bcb">
<img alt="Setting up the bot in the Bot page" width="500" src="https://github.com/user-attachments/assets/2930b2cb-7685-4424-a29d-6eb53abb6bcb" />
</a>
</div>

> [!NOTE]
> Save your **Bot Token** and paste it into your `.env` file as the `DISCORD_BOT_TOKEN`. Click on **Reset Token** if you don't see it.

<div align="center">
<a target="_blank" rel="noopener noreferrer" href="https://github.com/user-attachments/assets/0f8c2e92-0d2d-4e44-acf6-bc3b22b8aace">
<img alt="Bot Token" width="500" src="https://github.com/user-attachments/assets/0f8c2e92-0d2d-4e44-acf6-bc3b22b8aace" />
</a>
</div>

## OAuth page

Inside this page, we will be generating the _**bot invite URL**_ and inviting it into our server.

In order to do that, we need to set the _**scopes**_ and select the necessary _**permissions**_ for the bot. Since it's a minimal reminder bot, we also need minimal permissions. Copy the list of scopes and permissions below.

> **SCOPES**
- [x] **bot**
- [x] **applications.command**


> **PERMISSIONS**
- [x] **Send Messages**
- [x] **Embed Links**
- [x] **Attach Files**
- [x] **Read Message History**
- [x] **Use Slash Commands**


<div  align="center">
<a target="_blank" rel="noopener noreferrer" href="https://github.com/user-attachments/assets/f0929903-d163-4f2a-919c-428869de7c57">
<img alt="Scopes, Permissions and URL" width="500" src="https://github.com/user-attachments/assets/f0929903-d163-4f2a-919c-428869de7c57" />
</a>
</div>

> [!IMPORTANT]
> At the bottom, you'll see the URL. **This is the bot invite link.** Open it in your browser, select your server name, and click **Authorize**.

## Environment variables

Collect all your Discord environment variables and write them into your local `.env` file.

*(Create a copy of [**.env.example**](https://github.com/v0idsh/pingthing/blob/main/.env.example) and populate it with your information)*

```ini
# Copy the Public Key from the General Information page
DISCORD_PUBLIC_KEY=
# Copy the Application ID from the General Information page
DISCORD_APP_ID=
# Copy the Bot Token from the Bot page
DISCORD_BOT_TOKEN=
# Set your default Timezone here
DISCORD_DEFAULT_TZ=Europe/Madrid # this is the default Timezone I'm using in my case
```
> *More in [→ Project setup → Set up environment variables](https://github.com/v0idsh/pingthing/wiki/Project-setup#3-set-up-environment-variables)*
