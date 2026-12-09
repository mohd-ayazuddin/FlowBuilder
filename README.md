# Flow Builder

Flow Builder turns a business process into a visual walkthrough for client demos, onboarding, and training. Build the workflow on a canvas, switch to **Present** mode, and update each step as the people in the room work through it.

## Why I built it

I needed a better way to walk a client through creating a ticket. Before they could create one, they needed a job. Before they could create a job, they needed a customer, a job type, a commodity code, and resources. A slide could list those steps, but it couldn't show which ones the client had finished or what they needed to do next.

I built Flow Builder so the client could do the work while I guided the session. The canvas shows how the steps fit together, and Present mode makes it easy to see what's complete, what's in progress, and what's next. Flow Builder tracks the walkthrough; it doesn't create jobs or tickets in another system.

## See the workflow in action

![Illustrated ticket walkthrough: Customer, Job Type, Commodity Code, and Resources feed into Job, which leads to Ticket. Progress labels change as the presenter completes the steps.](assets/flow-builder-walkthrough.gif)

*Illustrated walkthrough of the built-in ticket sample. This is a diagram, not a screen recording.*

## Try the ticket sample

1. From the dashboard, select **Open sample workflow**. It opens an editable copy, even if you're signed out.
2. In **Build**, review how Customer, Job Type, Commodity Code, and Resources connect to Job, and how Job leads to Ticket.
3. Select **Present**. Use **Mark Complete** as each step is done, and use the previous and next controls to move through the walkthrough. The arrow keys navigate, **Space** marks the current step complete, and **Esc** returns to Build.
4. Back in the editor, use **Export** to download the flow as PNG, PDF, or JSON.

## What you can do

| Feature | How it helps |
| --- | --- |
| **Visual editor** | Arrange steps on a canvas, connect dependencies, and add notes so a colleague can follow the same walkthrough. |
| **Present mode** | Follow one step at a time. See completed, in-progress, blocked, and upcoming steps without keeping the editing controls on screen. |
| **Workflow dashboard** | Find, reopen, duplicate, pin, or favorite flows you want to reuse. |
| **Guest access** | Build and present without an account. Guest flows are stored in the current browser profile, not synced across devices. |
| **Optional cloud storage** | With Supabase configured, sign in to save flows to your account. You can choose to import local guest flows after signing in. |
| **Exports** | Share a PNG or PDF with someone who only needs to see the diagram, or keep a JSON copy of the flow data. |

## Run locally

You'll need **Node.js 20.9 or later** and npm. A current Node.js LTS release is recommended.

```bash
git clone https://github.com/mohd-ayazuddin/FlowBuilder.git
cd FlowBuilder
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000). You don't need Supabase to try the sample or create a local guest flow. Export any guest flow you want to keep before clearing your browser's site data.

### Enable accounts and cloud storage

1. Create a Supabase project. In its SQL Editor, run [`supabase-schema.sql`](supabase-schema.sql) to create the tables and row-level security policies used by the app.
2. Create `.env.local` in the repository root and add your project's URL and public client key:

   ```dotenv
   NEXT_PUBLIC_SUPABASE_URL=https://your-project-ref.supabase.co
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your-public-client-key
   ```

3. Enable email sign-in in Supabase. For local development, set the site URL to `http://localhost:3000` and allow `http://localhost:3000/auth/callback` as a redirect URL. Use your deployed origin and callback when hosting the app.
4. Restart the development server so it picks up the new configuration.

See the [Supabase setup guide](SUPABASE_SETUP.md) for more details. Don't commit `.env.local` or put a Supabase service-role key in a `NEXT_PUBLIC_*` variable.

## Tech stack

Flow Builder uses **Next.js**, **React**, and **TypeScript**. **React Flow** powers the canvas, **Tailwind CSS** styles the interface, **Framer Motion** handles transitions, and **Supabase** provides optional authentication and cloud storage.

## License

[MIT](LICENSE)
