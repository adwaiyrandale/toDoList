# Course Goals

A small React practice project for tracking course goals. Enter a goal to add it at the top of the list, or click a goal to remove it. Blank entries are rejected. The list lives in memory: refreshing brings back the two sample goals.

## Local development

The project has no backend or database. Its checked-in development commands are:

```sh
npm ci
npm start
```

This is a legacy `react-scripts` 4 project. On Node.js 25.8.1, dependency installation succeeds but the development server and production build fail during compilation. A compatible Node.js version has not been verified.
