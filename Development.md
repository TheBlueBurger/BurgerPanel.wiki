# Development

1. Download and install NodeJS and pnpm
1. Set up a MongoDB server. A docker-compose file is included to automatically set it up, use `docker-compose up` to use it.
1. Run `cd Server`, `pnpm install` and `pnpm dev` and choose port 3001 when it asks you
1. In another terminal, run `cd Web`, `pnpm install` and `pnpm dev`
1. Open http://localhost:55014/ in a browser

# Build
1. Download and install NodeJS and pnpm
1. Go into the Web directory, run `pnpm install` and `pnpm build`.
1. Copy the dist folder in the Web folder into the public folder in the Server folder
1. Run `pnpm i` and `pnpm build` to build it