## Getting Started
Like most React projects, this project is currently broken down by components.

The top-level component for this project is named [`<Story>`](https://github.com/UW-MAGIC-lab/hidden_village/blob/main/src/components/Story.js). That component does a few things:
1. Loads the holistic WASM module (and shows the accompanying loading screen -- necessary, given how large the module is).
2. Loads the [`StoryMachine`](https://github.com/UW-MAGIC-lab/hidden_village/blob/main/src/machines/storyMachine.js), which is the [very simple] state machine that's taking care of the base routing (see Xstate.js for more information about using these state machines).
3. Enabling the experiment to start using the `<Game>` Component.

The next bit to understand is the [`<Game>`](https://github.com/UW-MAGIC-lab/hidden_village/blob/main/src/components/Game.js) component. 

A game is divided into three discrete types of sections:
1. [`<Tutorial>`](https://github.com/UW-MAGIC-lab/hidden_village/blob/main/src/components/Tutorial.js)
2. [`<Chapter>`](https://github.com/UW-MAGIC-lab/hidden_village/blob/main/src/components/Chapter.js)
3. [`<Intervention>`](https://github.com/UW-MAGIC-lab/hidden_village/blob/main/src/components/Intervention.js)

To understand when/how each is rendered (and if there are bugs associated with transitions), you can look at the [`gameMachine`](https://github.com/UW-MAGIC-lab/hidden_village/blob/main/src/machines/gameMachine.js)

## Tutorial

As the title might suggest, Tutorial is meant to help to teach players how to use the new interface. It, too, has its own state machine that dictates internal transitions within the Tutorial.

## Chapter

Chapter is where the real complexity of the App lies. This Higher Order Component (HoC) is responsible for laying out and rendering the scene (including the realtime landmark stream for the player), rendering the dialogue, keeping track one when the dialogue is completed, and showing the [`<Experiment>`](https://github.com/UW-MAGIC-lab/hidden_village/blob/main/src/components/Experiment.js) module (in which players are asked to mimic poses and reason about the geometric conjectures).

You'll notice that the text that is used exists in a file called [`chapters.toml`](https://github.com/UW-MAGIC-lab/hidden_village/blob/main/src/scripts/chapters.toml). This structured text file enables us to make modifications to the script in a way that is decoupled from the code that runs it.

## Intervention

Finally, the intervention is an optional screen that can be rendered to do something in, perhaps the middle of the experiment. To progress through it, there is an event listener listening for a keypress of the letter "n" to progress to the next chapter.