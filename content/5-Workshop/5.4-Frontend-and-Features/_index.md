---
title : "Frontend and demo"
date : 2024-01-01
weight : 4
chapter : false
pre : " <b> 5.4. </b> "
---

# Connect the React PWA to the lab stack

#### Lab 5 · 8 min · Run locally

1. In the Lab 4 shell, retrieve the URL and probe two routes before signing in. Expect 200 from `/health` and 401 from `/me` without a token. Check the CloudFormation `ApiEndpoint` if you get 403.

~~~powershell
$api = ($o | Where-Object OutputKey -eq ApiEndpoint).OutputValue
curl.exe -i "$api/health"
curl.exe -i "$api/me"
curl.exe -i -X OPTIONS "$api/me" -H "Origin: http://localhost:5175" -H "Access-Control-Request-Method: GET" -H "Access-Control-Request-Headers: authorization"
if (!(Test-Path frontend/.env.local)) { Copy-Item frontend/.env.example frontend/.env.local }
~~~

2. Check the preflight allows that origin. Fill `frontend/.env.local` from Outputs using the table. Vite embeds these settings in browser code, so use only public identifiers.

| Vite | CloudFormation |
|---|---|
| `VITE_V5_API_URL` | ApiEndpoint (…/prod) |
| `VITE_V5_USER_POOL_ID` | UserPoolId |
| `VITE_V5_USER_POOL_CLIENT_ID` | UserPoolClientId |

3. Start Vite, open `http://localhost:5175` and check the sign-in screen. Restart Vite after changing variables. If the port is busy, free it to preserve the configured origin.

~~~powershell
npm.cmd run dev --prefix frontend
~~~

<!-- S09 health and unauthorized me -->

<figure align="center">
  <a href="../../images/5-Workshop/5.4-Frontend-and-Features/api-gateway.png"><img src="../../images/5-Workshop/5.4-Frontend-and-Features/api-gateway.png" alt="API Gateway shows the FinMate AI REST API as Available in Singapore." width="1000" loading="lazy"></a>
  <figcaption><em>API Gateway shows the FinMate AI REST API as Available in Singapore.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../images/5-Workshop/5.4-Frontend-and-Features/finmate-sign-in.png"><img src="../../images/5-Workshop/5.4-Frontend-and-Features/finmate-sign-in.png" alt="The FinMate AI sign-in screen served by Amplify Hosting." width="1000" loading="lazy"></a>
  <figcaption><em>The FinMate AI sign-in screen served by Amplify Hosting.</em></figcaption>
</figure>

#### Lab 6 · 8 min · Optional Amplify Hosting deployment

1. After the local check, stop Vite with Ctrl+C. Package the build with `index.html` at the archive root. Pick a fresh ZIP name if the file exists.

~~~powershell
npm.cmd run build --prefix frontend
Compress-Archive -Path frontend/dist/* -DestinationPath finmate-lab.zip
~~~

2. In Amplify → Create new app, choose manual deployment, create a lab app and upload the ZIP. Under Rewrites and redirects use the [Amplify SPA rule](https://docs.aws.amazon.com/amplify/latest/userguide/redirect-rewrite-examples.html) to rewrite client routes to `/index.html` with status 200 while preserving JS, CSS and images.
3. Run `sam deploy --guided --stack-name finmate-lab --region ap-southeast-1` again. Keep the Lab 3 email and settings. Set `AppOrigin` to the lab app’s HTTPS origin without a path or trailing slash. Review before approving.
4. Wait for `UPDATE_COMPLETE` and a successful Amplify deployment. Reload a nested route, then check sign-in and uploads in later labs. Restore the local origin and redeploy when switching back. If only the homepage loads, inspect the rewrite.

<!-- S10 Amplify deployment -->

<figure align="center">
  <a href="../../images/5-Workshop/5.4-Frontend-and-Features/amplify-production.png"><img src="../../images/5-Workshop/5.4-Frontend-and-Features/amplify-production.png" alt="Amplify Hosting shows the FinMate AI production branch as Deployed." width="1000" loading="lazy"></a>
  <figcaption><em>Amplify Hosting shows the FinMate AI production branch as Deployed.</em></figcaption>
</figure>

#### References

[Amplify – Manual deploys](https://docs.aws.amazon.com/amplify/latest/userguide/manual-deploys.html) · [API Gateway – CORS](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-cors.html)

---

[Workshop](../) · Next → [Lab 7 · Manual entries](../5.4-frontend-and-features/5.4.1-manual-transactions/)
