Github kind of sucks, so support for this is not native on github. To see these state diagrams, make sure to have [the following chrome extension enabled](https://chrome.google.com/webstore/detail/mermaid-diagrams/phfcghedmopjadpojhmmaffjmfiakfil?hl=en-US) (and view this page in chrome).

```mermaid
flowchart LR
initial[initial]-->da_anim[Directed Action Animation]
da_anim-->transition[Transition screen]
transition-->pose_match[Pose Match Sequence]
pose_match-->transition
transition-->conjecture[Show Conjecture]
conjecutre-->multiple_choice[Multiple Choice]
multiple_choice-->complete[complete task]
```
### Directed Action Animation
```mermaid
flowchart LR
init[initial]-->running[running]
running-->complete[complete]
```

### Pose Match Sequence
```mermaid
flowchart LR
init[initial]-->next[display next pose]
next-->matched[matched pose]
matched-->next
matched-->complete[completed pose sequence]
```
### Conjecture
```mermaid
flowchart LR
initial[initial]-->tf[truthiness evaluation]
tf-->cursor[cursor mode]
cursor-->next[next screen]
next-->explanation[truthiness explanation]
explanation-->cursor
next-->complete[completed conjecture]
```
### Multiple Choice
```mermaid
flowchart LR
initial[initial]-->cursor[cursor mode]
cursor-->selection[answer selection]
selection-->complete[completed conjecture]
```