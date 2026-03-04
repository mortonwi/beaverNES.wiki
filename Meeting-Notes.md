## Purpose:

Add quick summaries and action items.

- Who were the attendees?
- What was the type of meeting?
- What was the agenda?
- What is a summary of the discussion?
- What kinds of decisions did you make?
- What sort of action items came out of the meeting?

## Meeting 1/20/26

**Attendees**
- Anjelica Cucchiara
- Elvis Ardon
- Michael Angelo Bernadino

**Meeting Type** 
- Weekly Meeting

**Meeting Agenda**
- Discuss progress on the CPU development
- Plan submission for upcoming Discussion Board Post
- Brief overview of upcoming Sprint Plan

**Discussion Summary**  
Michael updated the group on his work for the CPU. The ROM Loader is in development, as well as the PPU. The team made a plan for what should be done by the end of the week.

**Decisions Made**  
The CPU will need to be finished in order to test other pieces of the emulator.

**Action Items**  
- Complete the upcoming Discussion Board  
- Start planning for the next Sprint Meeting


## Meeting 1/27/26

**Attendees**
- Anjelica Cucchiara
- Elvis Ardon
- Michael Angelo Bernadino
- William Morton

**Meeting Type** 
- Weekly Meeting

**Meeting Agenda**
- Discuss progress on personal development
- Plan submission for Progress Report #1 (Winter Term)

**Discussion Summary**  
Individual progress on core emulator components appears to be going well. The majority of the CPU implementation appears to have been done. Basic ROM Loading, PPU, and APU systems are being developed and showing good progress.  

**Decisions Made**  
William Morton will be the scrum master for the upcoming Progress Report #1 group assignment submission.  

**Action Items**  
All group members need to have their Progress Report #1 parts completed by EOD 1/28/26.  

## Meeting 2/3/26

**Attendees**
- Anjelica Cucchiara
- Elvis Ardon
- Michael Angelo Bernadino
- William Morton

**Meeting Type** 
- Weekly Meeting

**Meeting Agenda**
- Discuss progress on personal development

**Discussion Summary**  
- Individual progress on core emulator components appears to be going well. 

- APU implementation has started. Core structs and all sound channels defined and initialized. Basic pulse wave function implemented which currently returns a buffer.

- ROM loader successfully loads Mapper 0 titles, verified using Super Mario Bros ROM from reddit.

- PPU Implementation has started, more to be worked on.

**Decisions Made**  

No major decisions made.

**Action Items**  

- Submit Module 5 Standup Discussion - All
- Look into how CPU feeds into APU - Michael, William
- Continue refining PPU timing and register logic - Elvis
- Expand mapper support - Anjelica

## Meeting 2/10/26

**Attendees**
- Anjelica Cucchiara
- Elvis Ardon
- Michael Angelo Bernadino
- William Morton

**Meeting Type** 
- Weekly Meeting

**Meeting Agenda**
- Discuss progress on personal development
- Discuss upcoming priorities

**Discussion Summary**  
- Individual progress on core emulator components appears to be going well. 
- APU - 4 main delta channels expected to be done by end of week
- Work continues on UI branch to support audio buffer output
- PPU demo showcased, some register behavior done, still not complete, hoping to have these done by end of week (~70 should be done), Rendering logic will be tackled after.
- Triangle and noise channel ticking are to be implemented next, holding off on DMC - more complex
- Mapper 2 implementation targeted to be finished by end of week along with initial controller input handling
- Integrating a CPU Validation ROM for CPU testing purposes
- Finish bus routes based off components address range


**Decisions Made**  

- UI development to be approached as a shared responsibility. 

**Action Items**  

- Submit Module 6 Standup Discussion - All
- End of week actions described above :)

## Meeting 2/17/26

**Attendees**
- Anjelica Cucchiara
- Elvis Ardon
- Michael Angelo Bernadino
- William Morton

**Meeting Type** 
- Weekly Meeting

**Meeting Agenda**
- Discuss progress on personal development
- Discuss upcoming priorities

**Discussion Summary** 

- Recording session for Progress Report 2 planned for Thursday by Anjelica
- Will completed all four basic APU audio channels and has individual + noise tests running. Next step is generating audio output and playing the buffer.
- Michael successfully loaded nestest.nes through the ROM loader. Next step is integrating his CPU implementation to produce a trace log and compare it against the official nestest log.
- Elvis expects to finish the PPU by this weekend.
- Team plans to begin integration work next week.


**Decisions Made**  

- Team is interested in presenting at Expo and will look into requirements and deadlines.
- Input pipeline will start with keyboard input, then expand to controller support.

**Action Items**  

- Progress Report 2 Due Thursday, everyone should add notes by Wednesday
- Performance Evaluation Survey Due Thursday 

## Meeting 3/3/26

**Attendees**
- Anjelica Cucchiara
- Elvis Ardon
- Michael Angelo Bernadino
- William Morton

**Meeting Type** 
- Weekly Meeting

**Meeting Agenda**
- Discuss progress on personal development
- Discuss upcoming priorities

**Discussion Summary** 

- Significant progress on the emulator! It now boots and the title screen displays, though the program still has some instability.

- Elvis implemented several small but important fixes (include adjustments, minor helper functions) that prevent crashes and allow the emulator to start successfully. GDB debugging was used to diagnose. These changes will be pushed into his branch for the rest of the team to play around with.

- Scrolling behavior still needs work. Testing with Super Mario Bros. shows that the initial looping scroll is not functioning correctly.

**Decisions Made**  

- Team agrees that the project is roughly above 60–70% complete and should have enough progress to present a solid demo next week.

- Next meeting Sunday @ 5PM


**Action Items**  

- Scrolling bug will be initially tackled by Elvis, will delegate work to other's if help is needed!


