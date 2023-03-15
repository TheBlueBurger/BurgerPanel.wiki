# Development

1. Download and install NodeJS and pnpm
1. Set up a MongoDB server. A docker-compose file is included to automatically set it up, use `docker-compose up` to use it.
1. Run `cd Server`, `pnpm install` and `pnpm dev` and choose port 3001 when it asks you
1. In another terminal, run `cd Web`, `pnpm install` and `pnpm dev`
1. Open http://localhost:55014/ in a browser