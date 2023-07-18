# Development

1. Download and install NodeJS 
1. Set up a MongoDB server. A docker-compose file is included to automatically set it up, use `docker-compose up` to use it.
1. For the first time setting up, you'll need to run `pnpm prepare` in the Server directory to set up build info.
1. Run `cd Server`, `pnpm install` and `pnpm dev` and choose port 3001 when it asks you
1. In another terminal, run `cd Web`, `pnpm install` and `pnpm dev`
1. Open http://localhost:60145/ in a browser

# Build
1. Download and install NodeJS
1. Run `pnpm install` in the Web and Server directories
1. In the server directory, run `pnpm buildRelease`
1. It should automatically build the project and put all files in the _build folder. If you have the 7z command line utility installed, it will make a zip file too.