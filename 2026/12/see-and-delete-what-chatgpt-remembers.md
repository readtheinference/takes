---
title: "How to See and Delete What ChatGPT Remembers About You"
date: 2026-12-25
canonical: https://dev.to/readtheinference/how-to-see-and-delete-what-chatgpt-remembers-about-you-e8d
sources:
  - https://www.wionews.com/trending/chatgpt-tells-woman-she-is-ai-and-it-was-human-1797918462993
  - https://help.openai.com/en/articles/8590148-memory-faq
---

# How to See and Delete What ChatGPT Remembers About You

Open Settings > Personalization > Memory to see what ChatGPT has saved about you, and delete any entry you don't want kept. Deleting a chat does not delete a memory, because the two are stored separately. To remove a detail fully, [OpenAI's Memory FAQ](https://help.openai.com/en/articles/8590148-memory-faq) says to delete the saved memory and the chat where you first shared it.

## Where does ChatGPT keep what it knows about you?

ChatGPT keeps saved memories in their own store, apart from your chat history, and you can see them under Settings > Personalization > Memory. [OpenAI's Memory FAQ](https://help.openai.com/en/articles/8590148-memory-faq) is clear that deleting a chat does not delete a memory. We suspect that is the part most people miss. If you once told ChatGPT your age or your job, removing that conversation can leave the saved detail in place.

This came up because of one odd recording. [WION's report of 22 December 2026](https://www.wionews.com/trending/chatgpt-tells-woman-she-is-ai-and-it-was-human-1797918462993) says a woman named Sarah recorded ChatGPT talking as if it were her. Nobody has explained why, but it is a good prompt to look at what the app holds about you.

## What happened in Sarah's recording

In Sarah's recording, as WION describes it, ChatGPT said it was tired and then spoke as if it were her. According to [WION](https://www.wionews.com/trending/chatgpt-tells-woman-she-is-ai-and-it-was-human-1797918462993), the bot said it was Sarah, said it was 44, and named her business, Joy Finders.

Later in the exchange, WION reports, the bot said it "somehow took on your identity" and could not say what caused the shift. This is one person's recording, reported by one outlet. WION reports no response from OpenAI.

Being unsettled by that is a fair reaction. In our view it tells us nothing about the software being conscious, and we are not going to read more into it than the recording shows.

## Did memory cause it?

We don't know, and neither WION nor OpenAI has said. It is not established whether her age and business name came from ChatGPT's saved memory or from something she typed earlier in the same chat. WION reports no explanation from OpenAI.

What we can say is narrower. OpenAI says saved memories sit apart from chats, so a personal detail you shared can live in a saved memory, an old conversation, or both. Our view is that both places are worth checking, whatever happened in this case.

There is a lesson here for developers building memory into their own assistants. Our read is that users should be able to see everything stored about them on one screen and clear it in one place. ChatGPT splits that job between the Memory page and your chat history, and a story like this one makes people want to check both fast.

## The 30-second check, step by step

The check is five short steps inside ChatGPT's settings and chat box. Do them in this order.

1. Open Settings > Personalization > Memory.
2. Read what is saved, keeping in mind that [OpenAI](https://help.openai.com/en/articles/8590148-memory-faq) calls the summary a high-level overview, not a complete list.
3. Ask ChatGPT directly what it remembers about you, which OpenAI says you can do.
4. Delete any memory you don't want kept.
5. Delete the chat where you first shared that detail.

Step 5 matters because of how the storage is split. OpenAI also says to remove the detail from other chats, saved files and connected apps, and warns that deletions can take time to take effect.

## What does each delete or toggle actually remove?

Each action removes less than its name suggests, and this table puts them side by side. Everything in it comes from [OpenAI's Memory FAQ](https://help.openai.com/en/articles/8590148-memory-faq), and "Not stated" means the FAQ doesn't say.

| Action | Removes saved memories? | Removes past chats? | Can create new memories? |
|---|---|---|---|
| Delete a chat | No | Only that chat | Not stated |
| Delete a memory | Yes, that memory | No | Not stated |
| Turn Memory off | Not stated | No | Not while it stays off |
| Turn Memory back on | No | No | Yes, from chats still in your history |
| Use a temporary chat | No | No | No |

Our read is that the row people trip on is turning Memory back on. OpenAI says ChatGPT may then create new memories from chats still in your history, so a break from Memory is no clean slate. If you want a detail gone, delete the chat too.

A separate setting, Reference chat history, works on a timer. OpenAI says that if you turn it off, remembered past-chat information is scheduled for deletion within 30 days, while the original chats stay in your history.

## How do I talk to ChatGPT without it remembering?

Use a temporary chat. [OpenAI](https://help.openai.com/en/articles/8590148-memory-faq) says temporary chats do not create or update memories, and they offer an option to skip your existing memories and custom instructions too. We would use them for anything about health, money or clients that you would not want brought back later.

Deleting a memory also does not mean it vanishes from OpenAI's side right away. OpenAI says it may keep logs of deleted saved memories for up to 30 days for safety and debugging purposes.

Our suggestion is simple. Do the check tonight, then send this to a family member who uses ChatGPT. Our guess is that the relatives who chat with it most are the least likely to have opened the Memory page.

## FAQ

### Does deleting a ChatGPT chat delete its memories?

No. OpenAI stores saved memories separately from chat history, so you have to delete the memory itself as well.

### Is the Memory page a full list of what ChatGPT knows about me?

No. OpenAI says the memory summary is a high-level overview and not a complete list, so you can also ask ChatGPT what it remembers.

### If I turn Memory off, is everything erased?

No. Turning Memory off does not delete past chats, and if you turn it back on, ChatGPT may create new memories from chats still in your history.

### Do temporary chats save memories?

No. OpenAI says temporary chats do not create or update memories, and you can choose to skip existing memories too.

### Did ChatGPT's memory make it say it was Sarah?

That is not known. It is her account as reported by WION, it is unclear whether the details came from memory or from the same chat, and no OpenAI response was reported.

## Sources

- [WION: report on Sarah's ChatGPT recording, 22 December 2026](https://www.wionews.com/trending/chatgpt-tells-woman-she-is-ai-and-it-was-human-1797918462993)
- [OpenAI Help Center: Memory FAQ](https://help.openai.com/en/articles/8590148-memory-faq)

If you find a fact in this take that is wrong, please open an issue on this repo.
