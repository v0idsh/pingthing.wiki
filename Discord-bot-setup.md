1. Go to the [**Discord Dev Portal**](https://discord.com/developers/applications) and login with your Discord account
2. Create `New Application` 
<div padding-left="1000">
<img width="400" src="https://github.com/user-attachments/assets/edc7f06a-230d-4a3d-aeb0-0e9d7a63b9fb">
</div>

3. Inside of the `Bot` tab -> Leave **Server Members Intent** and **Message Content Intent** unchecked!
4. Check the following scopes in `OAuth -> URL Generator`
    - [x] **bot**
    - [x] **applications.command**
5. Check the following permissions in `OAuth -> URL Generator`
    - [x] **Send Messages**
    - [x] **Embed Links**
    - [x] **Attach Files**
    - [x] **Read Message History**
    - [x] **Use Slash Commands**

    At the bottom you'll see a URL. **This is the bot invite link.** Open it in your browser, select your server name, and click 
    **Authorize**.
5. Copy all the needed tokens and add them to Vercel or your `.env` file.
    ```ini
        DISCORD_PUBLIC_KEY= # you'll find it in the General Information page
        DISCORD_APP_ID= # you'll find it in the General Information page
        DISCORD_BOT_TOKEN= # you'll find it in the Bot page
    ```
6. Add the API interactions link under `General Information -> Interactions Endpoint URL` *(once you have deployed to Vercel for the first time)*
    ```
    # You'll have your URL once you have deployed on Vercel for the first time.
    # The link is your deployment link + "/api/interactions"
    https://yourappname-alpha.vercel.app/api/interactions
    ```