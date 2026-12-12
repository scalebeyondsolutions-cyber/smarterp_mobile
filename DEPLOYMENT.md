# SmartERP Mobile Deployment

The Expo client can be deployed to Vercel as a responsive web app. This publishes the mobile UI in a browser; it does not create Android or iOS store binaries. Native store builds still require a service such as EAS.

## Deploy the mobile web app to Vercel

1. Import the repository into Vercel as a separate project, or create a new Vercel project for it.
2. Set **Root Directory** to `mobile`.
3. Use the `Other` framework preset if Vercel does not detect Expo. The project is configured to run `npm run build` and serve the generated `dist/` directory.
4. Add these environment variables for the Vercel environments you plan to deploy:
   - `EXPO_PUBLIC_SUPABASE_URL`
   - `EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY`

   Set them to the same Supabase project URL and publishable key used by the web app's `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`. This connects both clients to the same Supabase Auth and database; do not create a second database or apply the migrations a second time. For preview deployments, use a separate Supabase project if you do not want test activity to reach production data.

   These `EXPO_PUBLIC_` values are compiled into the browser bundle and are public. Use only the Supabase publishable key; never set a service-role key or other server secret in the mobile project.
5. Deploy. Vercel builds the static site from `mobile/` using `npm run build`. Verify the deployed page loads and test sign-in, session persistence, and sign-out using an account in the configured Supabase project.

To build locally from the repository root:

```powershell
Set-Location mobile
npm ci
npm run build
```

The exported site is written to `mobile/dist/`. Configure the local `mobile/.env.local` with the same `EXPO_PUBLIC_` variables for local builds.

## Native Android and iOS releases

Vercel hosts the web build only. To distribute installable native apps through Google Play or the App Store, use EAS Build and configure the required platform identifiers, signing credentials, and store accounts. Use the same Supabase project URL and publishable key in the EAS environments as in the corresponding Vercel deployment. Apply database migrations to the Supabase project once, independently of client deployments.

The mobile app currently provides Supabase email/password sign-in and demonstration module cards; business workflows and role-aware mobile navigation are not yet implemented. Treat releases as previews until the mobile product scope is complete.

## References

- [Expo web deployment](https://docs.expo.dev/deploy/web/)
- [Expo environment variables](https://docs.expo.dev/guides/environment-variables/)
- [Vercel project configuration](https://vercel.com/docs/projects/project-configuration)
- [EAS Build](https://docs.expo.dev/build/introduction/)
