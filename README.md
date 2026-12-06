# AIRroot
Dependency management for all AIR projects

## History
AIRport grew to be too big and I split it up into multiple projects (AIRbridge, AIRway, AIRline) to make future development more focused and easier.

## Reason
All AIR projects share common libraries (mostly self-defined) and it makes sense to set them up only once (instead of having to do mostly redundant work for every project).  AIRroot accomplishes that.

## Build Directions:

1. First clone AIRroot

2. Directly in AIRroot directory clone the following other AIR projects:

* AIRbridge
* AIRline
* AIRport
* AIRWay

3. from AIRroot directory run:  

* npm i -g pnpm    (might need 'sudo npm i -g pnpm')
* npm install -g --allow-scripts=pnpm   (might need 'sudo ...')
* pnpm approve-builds   (if prompted select esbuild and press enter)
* pnpm add-external-dependencies
* pnpm install-ts-patch
* pnpm wire-dependencies
* pnpm clean-build

You should only have to re-run add-external-dependencies if external dependencies were added or changed.  You only need to re-run ts-patch if you are changing the different version of Typescript.

Likewise, you only have to run wire-dependencies if any of the dependencies (internal or external) were changed.

## Running [Filecoin Milestone 4 demo](https://youtu.be/F6wNVUD4Ud0?si=-pizyD-pz9rh2CqF)

1. from terminal in AIRline/UIs/angular run:

npm run start-conversations

2. from another terminal in AIRline/UIs/angular run:

npm run start-tasks

3. from terminal in AIRbridge/UI/ionic run:

npm run start

4. from terminal in AIRway/in-memory-server run:

npm run serve

5. navigate the first browser tab to:

https://localhost:4200/tabs/ui/localhost:3003

Notice the https protocol being used.

When opening the first window (Alice) after signing up make sure the 3 App iframes are in DOM (at the bottom, in the Elements tab of Developer Tools) before creating The Goal.

NOTE: Demo UIs are not perfect, make sure to click exactly the same buttons in the same order as in the demo.  Subsequently, use DevTools to put breakpoints and inspect the runtime flow.  App code in iframes is a good start.  On the framework side AIRport/engines/terminal/src/core/repository/RepositoryManager.ts createRepository() is a good place to watch.

## Running from a given library on

If you need to run the build/clean-build starting from a particular library (and going down the dependency chain) run:

pnpm clean-build $RELATIVE_PATH_TO_LIBRARY

Ex:  to run the build on ./AIRroot/AIRport/schemas/holding-pattern and all of the libraries that depend on it run

pnpm clean-build schemas/holding-pattern

## Troubleshooting

If you get unexpected missing dependencies (event though they are present in node_modules), run:

  unwire-dependencies

  wire-dependencies
  
  clean-build

## If it goes and doesn't work

What would happen if AIR "[boils](https://youtu.be/MpBSgHKYqJY?si=jsDr0TVUb2xFVd0b) the ocean"?  Well aliens would [claim](https://youtu.be/RTXszRHc0qs?si=hhW_pthlw9v_bxjs) the Western Hemoshere and we would have to allow [turning](https://youtu.be/ujxDA9VsQG4?si=nbzGqUI0-p8BMOHd) off of Verona's Via Roma, remove the telescope from Greenwich and either [move it](https://youtu.be/IP0sGH23TUk?si=_mY5u0cOGQP0NdOX) to NC Grande Terre, or [bite the bullet](https://youtu.be/IzyLMbl0Bh0?si=eaA7FMv8ohIuvtLU), build a seismograph station at the Chad-Libya-Niger border and [start](https://youtu.be/uzZaGWHeDlw?si=_iCAuOkjuGyWkv3L) bringing the [bright](https://data-independence-network.github.io/presentations/) future to America.