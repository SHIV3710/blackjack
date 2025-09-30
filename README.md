# MCP Project
In this project you will be developing an M(odel)C(ontext)P(rotocol) server to allow
an LLM to interact with a card game. The question has multiple parts and you should
solve each part before progressing to the next one. There is no golden answer or
specific check that must be passed at each part but each part has a sensible goal and
you should be able to judge if your solution meets the goal.

Start here: https://github.com/modelcontextprotocol to learn about
the Model Context Protocol. Only look at the Python SDK since this project
is based on the Python MCP SDK.

## Instructions
You have been provided with:
- This initial repository that has instructions for setting up a working environment (see the README)
- An API key that can be used to access the Anthropic API

This project requires at least Python 3.11, ensure that the Python interpreter
you are using meets this requirement.

It is recommended you setup a venv to install the requirements for this project,
though that is not required.

Setup requires installing the sources in this project as editable modules.
You should be able to just run this command to get started.

```shell
pip install -e . mcp-use
```

Implement the following functionality in order:

## Problem

### Part 1: MCP Stdio Server

Implement an MCP server that manages the state for playing Blackjack, acting as the card dealer.
The details for the Blackjack Game Play is available at:
https://bicyclecards.com/how-to-play/blackjack
You should follow the rules described in that document with exceptions described here.

Ignore the more advanced options of Splitting and Doubling down. You are not required to support them.
Additionally, there will be no notion of cutting the deck. Instead, the player can ask for the deck
to be reset and shuffled after any round of play. Also you can assume that there is only a single
player.

The MCP dealer should should support:
- Reset: This should reset the current score to zero for the player.
- Shuffle(Number_Of_Decks): This should reshuffle with the give number of decks (0-6)
- Deal(Bet): This should deal new hands (for player and dealer with face down rules) with the given bet (1-100) recorded.
- Hit: Deal the player an additional card
- Stand: Player passes turn to dealer who should then follow dealer rules and report outcome of the bet.
- Score: Report the current score for the player (which can be positive or negative)

Note: Score can be called at any time, it is just reporting the total won or lost (not including the in-progress round)
so far by the player.

Implement the MCP game server in `main.py`. The server should be a stdio server and
there is a simple starting file provided which you need to complete with the
game implementation. You should be able to test your game implementation directly
by piping JSON requests to:

```shell
echo <Some JSON> | python main.py
```

IMPORTANT: Implement this as an MCP stdio server (not an HTTP server). You **MUST** implement
the server using the MCP SDK that is available in the `mcp` python package. You can learn
about the SDK by looking at its git repo at https://github.com/modelcontextprotocol/python-sdk.
Do not implement the MCP wire protocol directly.

### Part 2

Create a testing script that  simulates a full sequence of interactivity with the
MCP server you just implemented. Exercise all the functions:
- Play two rounds of the game
- Print out all the interactions
- Report the final score
- Check that the end state matches expectations
- Create a script `run_test.sh` that be executed to run your test.

The test script can be as simple as:
```shell
python test.py
```
if you implement the test by completing `test.py`.

### Part 3: Configure an MCP Client to Play

Now you are going to use your MCP server and prompt the LLM so that the LLM plays
a game of blackjack against the dealer.

```shell
ANTHROPIC_API_KEY=<key> python python/chat.py
```

Modify `chat.py` so that the LLM completes a round of blackjack against the dealer.
- The script is setup to use Claude Haiku as the LLM
- Modify the implementation and system prompt so that it plays one round of the game.
- Commit a script `llm_play.sh` that gives an example invocation.

### Part 4: MCP Server Persistence

You should have noticed that it is not possible to resume play from the last round
preserving the state of deck and the current score because the MCP server resets to the blank state
on each command line invocation. That is because the MCP server is so far stateless.
In this step add support for state keeping.

Additionally we are going to change the LLM to instead allow the user to play the game with
natural language against the MCP server. So now, the LLM should inform the user of what is happening
and take their instruction on what to do next and perform the appropriate MCP operation. Essentially,
the LLM is now a natural language wrapper around the MCP dealer. In this final step you should do
the following:
- Save the state in a file after each operation so that it persists across invocations.
- Adjusts the prompts of the LLM so that it allows the user to play
- Add an interactive version of `chat.py` called `play.py` that allows the user to respond on the console.
- Commit a script `play_game.sh` invoking your client with suitable arguments.


## Documenting your work

To aid in judging your work it is important to record the details of how you approached the problem:
- The documentation and tools you used to develop the solution
- Any command lines or scripts you used for debugging and testing your work
- Logs of commands you ran indicating that things were working
- Multiple commits capturing your incremental progress
It is easiest to share all of these through the repo, feel free to commit markdown files into the repo recording this information. Similarly, add temporary scripts and logs to the repository so we can review them.

*NOTE: Limit your solution to a Python implementation. Do not try to use languages. Shell scripts are ok for documenting python invocations.*

## Expected Outcome
At the end of your task all of your work should be committed to the repository provided. Include a `SOLUTION.md` in one of your commits explaining the tests added and instructions on how to run and any scripts you created. `SOLUTION.md` should also explain in detail how you used any AI tools to support your work and give some indication of what code was written with the assistance of AI. Ideally, your commit messages will reflect if a substantial portion of the commit was AI generated.

## Evaluation Criteria

| Criteria | Description |
|----------|-------------|
| Working scripts | Scripts that can run the implemented code |
| Use of AI | Effective use of AI to achieve the goal |
| Quality of code | Subjective assessment of implementation |
| Documentation | Description of implementation |
