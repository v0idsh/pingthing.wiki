## Deployment

Vercel deployment is easy and straightforward, since Vercel handles everything automatically. You can deploy on Vercel through their Vercel CLI, push through the GitHub integration, or set up the project directly on their website.

1. Go to [**Vercel**](https://vercel.com/)
2. Create a `New Project`
3. Import the cloned/forked GitHub repository
4. Configure environment variables in Vercel dashboard
5. Deploy

<div align="center">
<a target="_blank" rel="noopener noreferrer" href="https://github.com/user-attachments/assets/19458190-558e-4cb5-a547-024e1b9569aa">
<img alt="Vercel Deployment" width="600" src="https://github.com/user-attachments/assets/19458190-558e-4cb5-a547-024e1b9569aa" />
</a>
</div>

## Update Discord Interactions Endpoint

Once you have deployed on Vercel for the first time, remember to update the _**Discord Interactions Endpoint URL**_ in the [**Discord Developer Portal**](https://discord.com/developers/applications).
```ini
# Set endpoint to:
https://your-project-name.vercel.app/api/interactions
```

<img src="https://github.com/user-attachments/assets/450fb6e4-7e96-4862-a855-3ba20c1a6f06" />

> *Check [→ Discord bot setup → General Information page](https://github.com/v0idsh/pingthing/wiki/Discord-bot-setup#general-information-page) for more*
