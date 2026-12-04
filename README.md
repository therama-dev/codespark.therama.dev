# CodeSpark

CodeSpark is a web-based code editor and in-browser JavaScript playground built with Angular 19, Monaco Editor, Tailwind CSS, and Babel Standalone.

## Features

- **Monaco Editor Integration**: Syntax highlighting, IntelliSense/auto-suggestions, word wrap, folding, and error markers (`src/app/homepage/editor.component.ts`).
- **In-Browser Code Execution**: Transpiles and executes JavaScript in the browser via `@babel/standalone` while capturing `console.log` output (`src/app/services/babel-transpiler.service.ts`).
- **Dynamic Language List**: Loads supported languages from `https://api.therama.dev/functions/v1/get-table-rows` (`src/app/services/api.service.ts`).
- **Dark / Light Theme**: Toggleable UI and Monaco Editor theme (`vs` / `vs-dark`) via `ThemeService`.
- **Responsive Layout**: Sidebar language selector, split editor/output panels, and Tailwind CSS styling.

## Tech Stack

- **Framework**: Angular 19 (`@angular/core` ^19.0.0) & TypeScript (~5.6.2)
- **Editor**: Monaco Editor (`monaco-editor` ^0.52.2, `ngx-monaco-editor-v2`)
- **Transpiler**: `@babel/standalone`
- **Styling**: Tailwind CSS, SCSS, Font Awesome, `ngx-toastr`
- **Testing**: Jest (`jest-preset-angular`)
- **Build & Deployment**: Custom Webpack (`@angular-builders/custom-webpack`) deployed to AWS S3 + CloudFront via GitHub Actions

## Project Structure

```text
├── .github/workflows/
│   └── deploy-to-s3.yml              # CI/CD workflow to build and sync dist/ to S3 & CloudFront
├── src/
│   ├── app/
│   │   ├── homepage/
│   │   │   ├── editor.component.ts   # Monaco Editor wrapper & worker setup
│   │   │   ├── homepage.component.*  # Main playground layout, sidebar, & Run action
│   │   │   └── homepage.module.ts
│   │   ├── models/
│   │   │   └── languages.model.ts    # SupportedLanguages interface
│   │   └── services/
│   │       ├── api.service.ts        # Fetches language rows from API
│   │       ├── babel-transpiler.service.ts # Babel transpile + eval execution
│   │       ├── compilation.service.ts      # Mock multi-language compilation service
│   │       ├── editor-state.service.ts     # RxJS editor & console state service
│   │       └── theme.service.ts            # Dark/light mode state
│   └── environments/                 # Environment API URL configuration
├── angular.json
├── jest.config.js
├── tailwind.config.js
└── webpack.config.js
```

## Local Development

1. Install dependencies (the CI workflow uses `--legacy-peer-deps` for peer dependency compatibility):

   ```bash
   npm install --legacy-peer-deps
   ```

2. Start the development server:

   ```bash
   npm start
   ```

   Open `http://localhost:4200/` in your browser.

3. Build for production:

   ```bash
   npm run build
   ```

4. Run unit tests:

   ```bash
   npm test
   ```

## License

MIT
