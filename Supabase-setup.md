## Creating the Supabase project

1. Go to your [**Supabase Dashboard**](https://supabase.com/)
2. Create a `New Project`
3. Give it a name
4. Generate a password for your project and save it
5. Choose the location of the server, _**whichever is closest to you**_

Leave everything else default and click on `Create Project` to finalize it.

<div align="center">
<a target="_blank" rel="noopener noreferrer" href="https://github.com/user-attachments/assets/49ba2517-3f2f-4624-a316-6356d0da5c41">
<img alt="New Supabase Project" width="500" src="https://github.com/user-attachments/assets/49ba2517-3f2f-4624-a316-6356d0da5c41" />
</a>
</div>

## Create the table

Inside your new project, click on `SQL Editor` and paste the following SQL code snippet, This will build the necessary table, enable _**Row Level Security**_ on it, and create a policy that allows all operations for service role and bypass RLS.

```sql
create table if not exists reminders (
    id uuid primary key default gen_random_uuid(),
    guild_id text not null,
    channel_id text not null,
    user_id text not null,
    message text not null,
    timezone text not null default 'Europe/Madrid',
    schedule_kind text not null check (schedule_kind in ('none','daily','weekly','monthly','first_friday','cron')),
    cron text null,
    rrule text null,
    next_run_at timestamptz not null,
    active boolean not null default true,
    created_at timestamptz not null default now()
);

create index if not exists reminders_next_run_idx on reminders (next_run_at) where active = true;

-- Enable RLS on the reminders table
ALTER TABLE reminders ENABLE ROW LEVEL SECURITY;

-- Create a policy that allows all operations for service role (bypasses RLS)
CREATE POLICY "Service role can do everything" ON reminders
    FOR ALL USING (true);
```

<div align="center">
<a target="_blank" rel="noopener noreferrer" href="https://github.com/user-attachments/assets/6229cba1-d753-4276-b420-6c197a985cf6">
<img alt="Supabase SQL table" width="700" src="https://github.com/user-attachments/assets/6229cba1-d753-4276-b420-6c197a985cf6" />
</a>
</div>


<p align="center"> You will see that the new table <b><i>reminders</b></i> has been created, with all the necessary columns.</p>

## Environment variables

From your Supabase project, you need to grab the `Project URL` and the `Service Role Key` so your app can access your newly created table.

| **Project URL** | **Service Role Key** |
|:---:|:---:|
| `Project Settings -> Data API` | `Project Settings -> API Keys` |
| <div align="center"><br><a target="_blank" rel="noopener noreferrer" href="https://github.com/user-attachments/assets/f57e3108-5c6d-4517-a65b-b3683cc94111"><br><img alt="Project URL" width="300" src="https://github.com/user-attachments/assets/f57e3108-5c6d-4517-a65b-b3683cc94111" /><br></a><br></div> | <div align="center"><br><a target="_blank" rel="noopener noreferrer" href="https://github.com/user-attachments/assets/4019fb4b-9696-424c-87de-0fb129aa99e4"><br><img alt="Service Role Key" width="300" src="https://github.com/user-attachments/assets/4019fb4b-9696-424c-87de-0fb129aa99e4" /><br></a><br></div> |

Populate your local `.env` file with this information.

```ini
SUPABASE_URL= # this is the Project URL
SUPABASE_SERVICE_ROLE_KEY= # get this from PROJECT SETTINGS -> API KEYS
```
> *More in [→ Project setup → Set up environment variables](https://github.com/v0idsh/pingthing/wiki/Project-setup#3-set-up-environment-variables)*

