---
title: "Catch Illegal Chess Moves From Claude or ChatGPT in Python"
date: 2026-12-29
canonical: https://dev.to/readtheinference/catch-illegal-chess-moves-from-claude-or-chatgpt-in-python-48mi
sources:
  - https://alexandershov.github.io/playing-chess-with-astra-and-fable/
  - https://anthropic.com/claude/fable
  - https://developers.openai.com/api/docs/models/gpt-6.2-astra.md
---

# Catch Illegal Chess Moves From Claude or ChatGPT in Python

Not reliably. In [one player's ten-game test](https://alexandershov.github.io/playing-chess-with-astra-and-fable/), Fable 5.2 lost 5-0 to the author and tried illegal chess moves in every game, while Astra 6.2 made one illegal move in five games. A language model writes its move as text and nothing inside it enforces the rules, so check every move with a rules engine such as python-chess.

## How do you check an AI's chess move in Python?

Keep your own board in python-chess and play a model's move only after it passes a legality test. This function handles one turn, with a cap of three tries.

```python
import chess

def get_checked_move(board, ask_model, max_tries=3):
    """Ask the model for a UCI move and play it only if it is legal."""
    error = None
    for _ in range(max_tries):
        reply = ask_model(board, error).strip()
        try:
            move = chess.Move.from_uci(reply)
        except ValueError:
            error = f"{reply!r} is not a UCI move like e2e4. Send one move only."
            continue
        if move in board.legal_moves:
            board.push(move)
            return move
        error = f"{reply} is not legal here. Position (FEN): {board.fen()}"
    raise RuntimeError(f"No legal move after {max_tries} tries. Last error: {error}")
```

Here `ask_model` is your own function: it sends the game and the last error to the model and returns its raw text. A bare square or a paragraph of chatter fails at `chess.Move.from_uci`. A well-formed move that breaks the rules fails at `move in board.legal_moves`.

The [python-chess core docs](https://python-chess.readthedocs.io/en/latest/core.html) describe `Board.legal_moves` as a dynamic list of legal moves. We use UCI because [the author asked the models for it](https://alexandershov.github.io/playing-chess-with-astra-and-fable/), with moves like e2e4 going straight into a chess GUI through a small Python UCI engine. Test the function on your installed python-chess version before you rely on it.

## What did the ten-game test show?

The LLM chess test showed one model holding up and the other falling apart. [The author](https://alexandershov.github.io/playing-chess-with-astra-and-fable/), who rates themselves about 2100 FIDE, played five games against each model through litellm with unlimited time.

| Model | Reasoning level | Score against the author | Illegal moves | Author's strength estimate |
|---|---|---|---|---|
| Astra 6.2 | xhigh | Author won 3-2 | One (Kf4, move 69 of game five) | About 1900 |
| Fable 5.2 | high | Author won 5-0 | At least one in every game | Under 1000 |

Fable ran on high reasoning because [litellm 1.109.0 did not support xhigh for it](https://alexandershov.github.io/playing-chess-with-astra-and-fable/). In our view, one notch of reasoning does not explain illegal chess moves in every game. The names match [OpenAI's gpt-6.2-astra](https://developers.openai.com/api/docs/models/gpt-6.2-astra.md) and [Anthropic's Claude Fable 5.2](https://anthropic.com/claude/fable), but the blog names no vendor, so that match is our inference.

## Which illegal moves did Fable try?

Fable tried the illegal replies below, all listed in [the author's game notes](https://alexandershov.github.io/playing-chess-with-astra-and-fable/), and our function rejects each one at one of two lines. We only use moves the blog records.

1. Game one: `g1`, meant as f2g1. A bare square fails at `chess.Move.from_uci`.
2. Game two: `e8d7`, meant as c8d7. It parses, so the `board.legal_moves` test stops it.
3. Game three: `f4e3` at move 24, which Fable then corrected. The legality test catches it.
4. Game four: `c8c5` at move 14 and `f6d7` at move 17. Both parse and both fail the legality test.
5. Game four, move 39: three illegal tries, including `f8f8` and `a8f8`, before 39...Bd7. With a cap of three, our loop would raise here instead of asking a fourth time.
6. Game five: an illegal move at move 19, then a correction.

Moves from empty squares and the rook that jumped over a bishop are valid UCI strings, so only the legality test catches them. Other replies were not moves at all: [Fable's first reply](https://alexandershov.github.io/playing-chess-with-astra-and-fable/) was a paragraph of explanation that crashed the chess interface, and it often wrote Wait mid-reply before changing its move. Our function turns that paragraph into an error message instead of a crash.

## Why do language models lose track of the board?

Our read is that a language model predicts its next move as text and has no rules engine inside. In a long game it must rebuild the board state from the move history every turn, and small slips add up.

A [ChessBench post dated July 28, 2026](https://jso.eecs.yorku.ca/?p=373) says a precomputed list of legal moves lifted Claude Opus's legal-move rate from 8% to 73%. It also says the best model tested, gemini-3.1-pro-preview, forfeits up to 8.5% of games to an illegal move, and weaker frontier models up to about a third.

[A LessWrong discussion](https://www.lesswrong.com/posts/F6vH6fr8ngo7csDdf/chess-as-a-case-study-in-hidden-capabilities-in-chatgpt) argues that banning illegal moves in the prompt probably won't work, because ChatGPT can't keep track of the board state well enough. The [LLM Chess benchmark](https://arxiv.org/html/2512.01992v1) allows at most three attempts per turn, the same cap our code uses.

## Does this mean Fable 5.2 is a weak model?

No, and ten chess games cannot show that. [Anthropic calls Claude Fable 5.2](https://anthropic.com/claude/fable) its "most capable model for technical work" and offers it in Claude apps for Pro, Max, Ultra, Team and Enterprise users, and through the API as claude-fable-5-2.

This was one player and ten games, run through the API at chosen reasoning levels, not in the consumer apps. The vendor match is our reading of the names, and the Elo numbers are the author's estimates.

Our view: chess tests whether a model follows fixed rules over many turns, and Fable did badly at that here. It says little about how well the model writes code. It does show that a confident reply from a top-tier model can break basic rules.

## Where else should you put a rules check?

Put one anywhere a model's output feeds a system with hard rules. Check the output with code that enforces those rules, send the error back, cap the retries, and fail loudly.

For JSON, a schema validator plays the part of `board.legal_moves`. Generated SQL can go through a parser before it reaches the database, and generated code can face your test suite before it merges.

Catching illegal chess moves from Claude or ChatGPT takes about fifteen lines, and the same shape fits most structured output. A paid model can give you a confident answer that breaks basic rules, so let your code have the final say.

## FAQ

### Can ChatGPT or Claude play a full game of chess without illegal moves?

Not reliably. In this test Fable 5.2 tried an illegal move in all five games and Astra 6.2 in one of five.

### How do I stop an AI from making illegal chess moves?

Check each move against `board.legal_moves` in python-chess before it reaches the board. Send the error back when a move fails, and stop after a fixed number of retries.

### Does telling the model not to make illegal moves help?

Probably not much. The LessWrong discussion argues the failure comes from losing track of the board, and in the ChessBench post a list of legal moves helped far more.

### Were these games played in the Claude or ChatGPT apps?

No. The author used the API through litellm at set reasoning levels, so results in the apps may differ.

### How strong were the models at chess?

The author put Astra 6.2 at about 1900 Elo and Fable 5.2 at under 1000. Those are personal estimates, not official ratings.

## Sources

- [Playing chess with Astra and Fable (alexandershov.github.io)](https://alexandershov.github.io/playing-chess-with-astra-and-fable/)
- [Claude Fable (Anthropic)](https://anthropic.com/claude/fable)
- [gpt-6.2-astra (OpenAI developer docs)](https://developers.openai.com/api/docs/models/gpt-6.2-astra.md)
- [Core (python-chess documentation)](https://python-chess.readthedocs.io/en/latest/core.html)
- [ChessBench post, July 28, 2026 (jso.eecs.yorku.ca)](https://jso.eecs.yorku.ca/?p=373)
- [Chess as a case study in hidden capabilities in ChatGPT (LessWrong)](https://www.lesswrong.com/posts/F6vH6fr8ngo7csDdf/chess-as-a-case-study-in-hidden-capabilities-in-chatgpt)
- [LLM Chess (arXiv 2512.01992)](https://arxiv.org/html/2512.01992v1)

If a fact in this article is wrong, please open an issue in this repo.
