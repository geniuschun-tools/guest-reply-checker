# Vacation Rental Guest Reply Checker

Tell a guest 3 PM when check-in is 4 PM, and they'll be standing at the door at 3.

This Claude Code plugin is for short-term and vacation rental hosts. It adds one agent, `guest-reply-check`. Give it the guest's message, your reply and your property notes. It checks that every question got an answer and that every time, fee and promise matches your notes.

The agent can read and search files. It can't edit your reply or message a guest.

## Try it

The `examples` folder has a made-up guest message, property notes and two replies. From this folder, ask Claude one of these:

> Check examples/reply.md with guest-reply-check. The guest wrote examples/guest-message.txt and my notes are examples/property-notes.txt

> With guest-reply-check, check only the times and fees in examples/reply.md against examples/property-notes.txt

> Use guest-reply-check on examples/reply-good.md. The guest wrote examples/guest-message.txt and my notes are examples/property-notes.txt

The first reply has five planted mistakes: a wrong check-in time, a wrong pet fee, a parking space that doesn't exist, a door code sent too early and a question about a crib that nobody answered. It may also point out that the notes never say parking is free. The last reply should pass.

## Use it with your own place

Write your notes in a plain text file: times, fees, guest limit, pets, parking and what you don't share before arrival. Paste the guest message and your reply into two more files. Leave out guest names and booking numbers you don't need.

## Limits

- It only knows what is in your notes. If they are out of date, the check is too.
- Our tests are small. It can miss things, so read the reply before you send it.
- It doesn't connect to any booking site and doesn't give legal advice.
- You need Claude Code and your own account. Each check uses your normal usage.

## Privacy

The plugin has no server, hooks or scripts, and it collects nothing. Claude Code reads your files the same way it does in any session.

## More from the maker

I also sell the [Guest Reply System](https://geniuschun.gumroad.com/l/guest-reply-system), which drafts replies from your own property notes and checks them. This plugin works on its own.

## Questions and problems

Open an issue at https://github.com/geniuschun-tools/guest-reply-checker/issues. Please leave out private text from your files.

MIT license.
