Deploy this project to Vercel and return the live URL. Use `npx vercel` throughout — no global install required.

Follow these steps exactly:

1. Check login status by running:
   ```
   npx vercel whoami 2>&1
   ```
   If the output says "not logged in" or shows an error, tell the user:
   > Please run `! npx vercel login` in the prompt to authenticate, then run this command again.
   Stop here until they confirm they are logged in.

2. Build the project to confirm it compiles without errors:
   ```
   npm run build 2>&1
   ```
   If the build fails, show the error and stop.

3. Deploy a production build:
   ```
   npx vercel --prod --yes 2>&1
   ```
   On first deploy, Vercel will ask a few questions. The `--yes` flag accepts all defaults:
   - Framework: Vite (auto-detected)
   - Build command: `npm run build`
   - Output directory: `dist`

4. Parse the command output for the production URL. It looks like:
   ```
   Production: https://your-project-name.vercel.app
   ```

5. Report the URL clearly to the user so they can open it in a browser.

If any step fails, show the exact error message and suggest a fix.
