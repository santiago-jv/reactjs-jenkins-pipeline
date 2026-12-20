# React Jenkins pipeline

Vite and TypeScript demo for a Jenkins pipeline. The app starts in `src/main.tsx` and renders `src/App.tsx`.

## Local development

The `Jenkinsfile` checks out the project, builds the frontend and uploads the output to S3. Use the local commands below to test the build without publishing. Review the destination and Jenkins credentials before running the deployment stage.

```sh
npm ci
npm run dev
```

Run `npm run build` to check the production build locally.
