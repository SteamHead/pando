# Seed Swap design

**The decision so far: Seed Swap starts as a teacher-run, asynchronous exchange
of card-game parts (card art and card text) between classes at different
schools. A class opens slots in its own game, students elsewhere fill them, and
the asking class chooses what to use. Nothing is scored, nothing submitted is
thrown away, and children stay pseudonymous. Everything beyond card games is
direction, not decision.**

Recorded 2026-12-17 (manual), from planning conversations between October and
December 2026. Nothing here has been tested in a classroom yet.

---

## Why this exists

Classes at different schools want to work together, but each school's
messaging app only reaches its own students, parents and teachers. Today every
handoff between schools goes through one person, and that person's free time
decides how much collaboration happens. Seed Swap is meant to let the work
travel without a courier.

It follows how SteamHead already teaches:

- **Create more than consume.** Digital tools are mostly for making. Consuming
  is fine when it is genuinely the better option, not as filler.
- **Fit the class in front of you,** rather than relying on pre-packaged
  content.
- **Collaboration across different skill levels and goals** is a core skill.
- **Agency.** Projects are open-ended, and students decide what to make.
- **Work with a life after the grade.** Motivation comes from choosing what to
  make and from showing it to a real audience. Another school is an audience.

It is meant to supplement the school day (early finishers, stretch goals,
semi-directed free choice), not to drive it.

## Decided

### Asynchronous first

Classes do not need to be online at the same time. Synchronous work would be
limited to the hours two teachers could line up; asynchronous work lets a much
larger group of students be asked, eventually worldwide. If asynchronous
exchange cannot be made to work, occasional synchronous sessions are the
fallback.

An ask works asynchronously when it is:

1. **Separable:** a piece with clear edges.
2. **Specified:** it says what "done" looks like (size, format, theme).
3. **Non-blocking:** the class that asked has other parts to work on while it
   waits. Planning a project so you are never stuck waiting is a skill worth
   teaching in itself.
4. **One sitting's worth:** a helper can finish it in one class period.

### Files travel, objects stay

What moves between schools is digital files. Paper, cardboard and printers stay
in each room, and the asking class prints locally. This works for physical
projects too: a 3D-print file or a laser-cut design can be made at one school
and fabricated at another.

### Card games are the first test project

Games for fun, flashcards for learning, or other uses of cards. Cards are cheap
to print, quick to play, and made of parts with clear edges. The first
exchangeable parts are **card art and card text** (rules or content), both of
which count as "assets."

The test of a swap is whether the resulting game is fun to play.

Card games were chosen over game coding partly because AI is changing what
coding practice looks like; physical and printed work keeps the making in the
room.

### Slots and choosing

A class builds a project and leaves **slots** open, each with a spec ("a
63×88 mm card, a forest creature, black and white"). Students at other schools
submit versions. The asking class chooses which to use, or passes. This is the
pull-request model from open-source software: someone offers a change, and the
owner decides.

### Nothing goes in the bin

Every submission, chosen or not, goes into a shared library that other classes
can browse and use.

### No scores, more hands

Submissions are never graded. If something needs more work, the only signal is
a single yes/no "needs more hands" flag, raised by the receiving teacher or
suggested by an AI feedback step. A flagged task brings in more helpers rather
than rejecting the work. (The idea comes from Cory Doctorow's novel
*Walkaway*, where people build together without keeping score.)

The first contributor on a flagged task can join the new helpers (the default
we hope for), hand it off, or watch and learn. All three paths keep their
credit.

The record logs participation, not quality: everyone who worked on something
gets a contribution entry. Leaderboards are out.

### Feedback is part of every exchange

Testing and feedback are not a separate category of ask. Every exchange ends
with the receiving class reporting back, so helpers see what their work made
possible. That report shows the object, not the child: the finished cards, the
game being played with hands only, a tally of plays. Narration is text, the
teacher's voice, or synthetic speech, never a child's own voice.

### AI-made assets are allowed

AI-generated card art and card text may be submitted. The measure is whether
the game is fun, not whether it is an art lesson.

### Privacy

- **Pseudonymous.** No names, faces or voices travel between schools.
- **Who can contact a student** is the central question, and the answer is:
  their teachers, and supervised exchanges between classes.
- **Private sharing.** Work moves between schools privately and is never
  posted publicly. Anything a child makes must be fully deletable.
- **Teachers first.** The first version is teacher accounts only: teachers
  connect, share privately, and run the exchange. Students come later, inside
  a space their teachers control.
- **Parents** can see their own child's work.
- **Schools are never listed publicly.** Two schools that know each other
  connect on purpose, for example by exchanging an invitation code by email.

### Language

Kid-focused first, grassroots economy second.

- With students: challenges, helpers, "I gave help / I got help,"
  contributions.
- With developers and economy audiences: micro-exchanges, contribution records,
  grassroots economy.
- With teachers and parents, avoid "transact" and "tracking"; they sound
  commercial and like surveillance.

## Direction, not yet decided

In rough order:

1. **More asset types:** 3D-print and laser-cut files.
2. **Asking for help on any project,** not just filling slots in card games.
3. **Seeds.** Promises of future work exchanged between student groups,
   modelled on Grassroots Economics' commitment pooling (the Sarafu network).
   A seed is a commitment, not a reward. The earlier working name for these was
   "Beans," and the project's earlier names were SHteamBeans and Networked
   Students.
4. **AI help, each step approved by a teacher:**
   - matching classes, using class-level information only (grade, project type,
     timing), never a profile of a child;
   - feedback on a draft before it is submitted, never acting as a gate;
   - breaking a big ask into pieces sized for a student.

   AI runs inside a harness that can load any model, with a rule built in from
   the start: student work only goes to models the school has approved, and
   self-hosted models are the default.

## Open questions

1. **What it runs on.** Under consideration: Farcaster (identity and discovery
   between adults, possibly as a mini app surfacing the student layer to
   teachers and parents), Bitsocial (a peer-to-peer protocol whose founder has
   suggested building a custom challenge for this), and plain self-hosting.
   Concerns recorded so far: public, permanent posts conflict with "fully
   deletable"; peer-to-peer swarms can expose network addresses; and Bitsocial's
   design guarantees that nobody can control who reaches whom, the opposite of
   what students need. These may still suit the teacher-to-teacher layer.
2. **The unit of exchange.** October's notes say student groups (with kids
   managing membership informally), December's say classes. Groups within
   classes, with teachers connecting classes, would fit both.
3. **Seeds on a blockchain.** Commitment pooling on Celo is public and
   permanent. A possible split: only group-level, pseudonymous commitments go
   on-chain, and student work never does. Not decided.
4. **How the first contributor's paths work in practice** when a task is
   flagged, beyond the three named above.
5. **Media consent** rules for results shared between schools, per district.
6. **US student-privacy law** (COPPA and FERPA) for any deployment that uses a
   commercial AI service.
7. **File formats** that make card art and card text easy to print anywhere.

## Inspirations

Grassroots Economics and Sarafu; Network School and *The Network State*;
project-based learning; Scratch's remix culture; open-source pull requests;
Cory Doctorow's *Walkaway*; and seed libraries and seed swaps, which give the
project its name.
