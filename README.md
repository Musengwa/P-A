"# P-A" 
## About the project
 
This is a personal assistant app that takes notes, sends reminders and has a bit of an attitude. It is also a challenge in backend development and data mining: the aim is to build an assistant that learns from how you actually use it, not just from what you say you will do.
 
Most productivity apps store what you type and wait for you to come back. This one is meant to notice things. It looks at what you write, what you finish, what you keep postponing and what you ignore, then uses that to help you (and occasionally to call you out).
 
## Planned features
 
### Quick capture
There is one input box for everything. Type or paste whatever is on your mind, and the backend works out whether it is a note, a reminder, a task or an expense. Writing "Call Mum Friday" should create a reminder without you filling in a form.
 
### Search by meaning
You should be able to find a note even if you don't remember the words you used. Searching for "that idea about the bus app" should bring up the right note. Related notes are also linked to each other automatically.
 
### Pattern mining
The app tracks what you postpone, when you tend to finish things and which topics keep coming back. These patterns drive its suggestions and most of its sarcasm. If you snooze the same task six times, expect it to ask whether you are ever going to do it.
 
### Smart reminder timing
Reminders are timed around when you usually act on them, so they arrive when you are more likely to do something about them.
 
### Daily and weekly digests
A short summary shows what is due, what slipped and what you keep mentioning but haven't turned into a task.
 
### Commitment detector
The app picks out promises hidden in your notes, such as "I'll send it tomorrow", and offers to track them for you.
 
### Snark dial
You choose how sharp the personality is: off, mild or brutal. The app should drop the jokes on its own for serious subjects, such as health or loss.
 
## How it learns
 
Every time you create, complete, snooze or ignore something, the app records it in an event log. This history is what the pattern mining and reminder timing are built on, so the app should become more useful the longer you use it.
 
## Roadmap
 
1. Quick capture, reminders and the event log
2. Search by meaning and linked notes
3. The snarky personality
4. Pattern mining, smart timing, digests and commitment detection
 
## Project status
 
The project is in the planning stage. The features above describe what it is intended to do.
 
