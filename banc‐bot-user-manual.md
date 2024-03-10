@banc-bot is a slackbot that makes it easy to interact with the BANC's annotations, e.g. labels that describe cell types, proofreading status, etc in the dataset. Interacting with @banc-bot involves simply typing messages to it in a Slack direct message. This manual will tell you everything you need to know about how to chat with the bot to get the information you want or to post new annotations yourself. (@banc-bot doesn't run anything fancy like GPT to help interpret 

To interact with the BANC's annotations effectively, it will help to first familiarize yourself with the current list of annotations we use, listed [here](Annotations-(cell-types,-etc.))

## Find certain types of cells
Example messages you can send to the bot to test out the `find` feature:
> find neck motor neuron

> find neck motor neuron and soma on left

> find neck motor neuron and soma on left and not soma in VNC

As shown in the examples, send the bot a message starting with the word "find" followed by the term you want to search for, or a combination of search terms separated by `and`, optionally with `not` to exclude some terms. You can use as many terms as you want separated by `and`s.

Currently, you can't use `or` – for example if you want to search for all ascending OR descending neurons that have their soma on the left side, currently the best option is to do two searches one after the other: "find ascending and soma on left" and then "find descending and soma on left". If an `or` feature would help you, feel free to send Jasper a message on Slack about it and maybe he'll do it :)


## Miscellaneous
- @banc-bot's source code is available in the current GitHub repository, [here](https://github.com/jasper-tms/the-BANC-fly-connectome/blob/main/slackbots/annotation_bot.py). If you're interested in setting up your own slackbot to do something similar, instructions are written at the top of the source code that describe how to do it.
- If you have suggestions for improvements or new feature requests, feel free to [open a new issue](https://github.com/jasper-tms/the-BANC-fly-connectome/issues) or post about it on the FlyWire Slack workspace to discuss it with other members of the community.