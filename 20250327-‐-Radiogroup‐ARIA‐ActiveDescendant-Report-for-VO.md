# Stress Test Run - Completed 2025-03-27T18:14:36.442Z

* __Total Tests:__ 225
* __Total Equal %:__ 97.33%
* __Number of runs per combo:__ 5
* __Test Plans:__

  * tests/radiogroup-aria-activedescendant

* __Test Matrix:__

  * voiceover-test.yml
    * safari
    * chrome
    * firefox

## Summary by Test Plan

| Test Plan | Total Tests | Equal Responses | Equal % |
| --- | --- | --- | --- |
| tests/radiogroup-aria-activedescendant | 225 | 219 | 97.33% |

## Summary by AT

| AT | Total Tests | Equal Responses | Equal % |
| --- | --- | --- | --- |
| VoiceOver | 225 | 219 | 97.33% |

## Summary by Browser

| Browser | Total Tests | Equal Responses | Equal % |
| --- | --- | --- | --- |
| safari | 75 | 72 | 96.00% |
| chrome | 75 | 72 | 96.00% |
| firefox | 75 | 75 | 100.00% |

## Summary by All

| Test Plan | AT | Browser | Total Tests | Equal Responses | Equal % | Heading Link |
| --- | --- | --- | --- | --- | --- | --- |
| tests/radiogroup-aria-activedescendant | VoiceOver | chrome | 75 | 72 | 96.00% | [#](#testsradiogroup-aria-activedescendant-voiceover-chrome) |
| tests/radiogroup-aria-activedescendant | VoiceOver | firefox | 75 | 75 | 100.00% | [#](#testsradiogroup-aria-activedescendant-voiceover-firefox) |
| tests/radiogroup-aria-activedescendant | VoiceOver | safari | 75 | 72 | 96.00% | [#](#testsradiogroup-aria-activedescendant-voiceover-safari) |

## tests/radiogroup-aria-activedescendant VoiceOver chrome


### Run Logs

* [Run #0](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/14111320325)
* [Run #1](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/14111320600)
* [Run #2](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/14111320691)
* [Run #3](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/14111518538)
* [Run #4](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/14111523694)

### Test Number: 1

__tests/radiogroup-aria-activedescendant VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      heading level 3
                  Pizza Crust
      You are currently on a heading level 3. 
      Pizza Crust
                  radio group
      Pizza Crust             You are currently in a radio group.               
      Regular crust
                  radio button, 1 of 3
      You are currently on a radio button, 1 of 3. To select this 
    option, press Control            -Option            -Space. 
Response 2:
      Regular crust
                  radio button, 1 of 3
                  Pizza Crust
                  radio group
      You are currently on a radio button, 1 of 3. To select this 
    option, press Control            -Option            -Space. 
Response 3:
      Regular crust
                  radio button, 1 of 3
      You are currently on a radio button, 1 of 3. To select this 
    option, press Control            -Option            -Space. 
```

### Test Number: 2

__tests/radiogroup-aria-activedescendant VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      end of
                  Pizza Crust
                  radio group
      Pizza Crust             You are currently in a radio group.               
      Thin crust
                  radio button, 3 of 3
      You are currently on a radio button, 3 of 3. To select this 
    option, press Control            -Option            -Space. 
Response 2:
      Regular crust
                  radio button, 1 of 3
                  Pizza Crust
                  radio group
      You are currently on a radio button, 1 of 3. To select this 
    option, press Control            -Option            -Space. 
Response 3:
      Run Test Setup
                    dimmed             button
      You are currently on a button. This item is dimmed. 
```

### Test Number: 5

__tests/radiogroup-aria-activedescendant VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      heading level 3
                  Pizza Crust
      You are currently on a heading level 3. 
      Pizza Crust
                  radio group
      Pizza Crust             You are currently in a radio group.               
      Regular crust
                    selected             radio button, 1 of 3
      You are currently on a selected radio button, 1 of 3. 
Response 2:
      Regular crust
                    selected             radio button, 1 of 3
                  Pizza Crust
                  radio group
      You are currently on a selected radio button, 1 of 3. 
Response 3:
      Regular crust
                    selected             radio button, 1 of 3
      You are currently on a selected radio button, 1 of 3. 
```
#### Divergent responses from [Run 2](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/14111320691):
```diff
- Expected
+ Received

  Response 1:
+       link
+                     Navigate forwards from here
        heading level 3
                    Pizza Crust
        You are currently on a heading level 3. 
        Pizza Crust
                    radio group
        Pizza Crust             You are currently in a radio group.               
        Regular crust
                      selected             radio button, 1 of 3
        You are currently on a selected radio button, 1 of 3. 
  Response 2:
        Regular crust
                      selected             radio button, 1 of 3
                    Pizza Crust
                    radio group
        You are currently on a selected radio button, 1 of 3. 
  Response 3:
        Regular crust
                      selected             radio button, 1 of 3
        You are currently on a selected radio button, 1 of 3. 
```

### Test Number: 6

__tests/radiogroup-aria-activedescendant VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      end of
                  Pizza Crust
                  radio group
      Pizza Crust             You are currently in a radio group.               
      Thin crust
                    selected             radio button, 3 of 3
      You are currently on a selected radio button, 3 of 3. 
Response 2:
      Thin crust
                    selected             radio button, 3 of 3
                  Pizza Crust
                  radio group
      You are currently on a selected radio button, 3 of 3. 
Response 3:
      Run Test Setup
                    dimmed             button
      You are currently on a button. This item is dimmed. 
```

### Test Number: 10

__tests/radiogroup-aria-activedescendant VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      Pizza Crust
                  radio group 
      Pizza Crust             You are currently on a radio group.               
      heading level 3
                  Pizza Crust
      You are currently on a heading level 3. 
      link
                    Navigate forwards from here
      You are currently on a link. To click this link, press 
    Control            -Option            -Space. 
Response 2:
      Leaving Radio Group Example Using aria-activedescendant. 
    Entering tab bar Tab bar, 7 tabs group.               close 
    tab             button
      Close             You are currently on a button, inside of a 
    selected tab, group. To click this button, press Control            
    -Option            -Space.               
Response 3:
        Navigate forwards from here
                  link
      You are currently on a link. To click this link, press 
    Control            -Option            -Space. 
```

### Test Number: 11

__tests/radiogroup-aria-activedescendant VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      end of
                  Pizza Crust
                  radio group 
      Pizza Crust             You are currently on a radio group.               
      link
                    Navigate backwards from here
      You are currently on a link. To click this link, press 
    Control            -Option            -Space. 
Response 2:
      Leaving Radio Group Example Using aria-activedescendant. 
    Entering toolbar.               show sidebar             
    button
      Show sidebar             You are currently on a button, 
    inside of a toolbar. To click this button, press Control            
    -Option            -Space. To navigate items on this 
    toolbar, press Control            -Option, and then Up 
    Arrow, Down Arrow, Left Arrow, or Right Arrow. To exit this 
    toolbar, press Control            -Option            -Shift            
    -Up Arrow.               
Response 3:
        Navigate backwards from here
                  link
      You are currently on a link. To click this link, press 
    Control            -Option            -Space. 
```

### Test Number: 20

__tests/radiogroup-aria-activedescendant VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      Deep dish
                  radio button, 2 of 3
      You are currently on a radio button, 2 of 3. To select this 
    option, press Control            -Option            -Space. 
Response 2:
      Deep dish
                  radio button, 2 of 3
      You are currently on a radio button, 2 of 3. To select this 
    option, press Control            -Option            -Space. 
```

### Test Number: 21

__tests/radiogroup-aria-activedescendant VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      Regular crust
                  radio button, 1 of 3
      You are currently on a radio button, 1 of 3. To select this 
    option, press Control            -Option            -Space. 
Response 2:
      Regular crust
                  radio button, 1 of 3
      You are currently on a radio button, 1 of 3. To select this 
    option, press Control            -Option            -Space. 
```

### Test Number: 22

__tests/radiogroup-aria-activedescendant VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      Deep dish
                    selected             radio button, 2 of 3
      You are currently on a selected radio button, 2 of 3. 
Response 2:
      Deep dish
                    selected             radio button, 2 of 3
      You are currently on a selected radio button, 2 of 3. 
```
#### Divergent responses from [Run 2](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/14111320691):
```diff
- Expected
+ Received

  Response 1:
-       Deep dish
-                     selected             radio button, 2 of 3
-       You are currently on a selected radio button, 2 of 3. 
+       end of             main 
+       You are currently on a main, inside of web content.  To exit 
+     this web area, press Control            -Option            
+     -Shift            -Up Arrow. 
  Response 2:
        Deep dish
                      selected             radio button, 2 of 3
        You are currently on a selected radio button, 2 of 3. 
```

### Test Number: 23

__tests/radiogroup-aria-activedescendant VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      Regular crust
                    selected             radio button, 1 of 3
      You are currently on a selected radio button, 1 of 3. 
Response 2:
      Regular crust
                    selected             radio button, 1 of 3
      You are currently on a selected radio button, 1 of 3. 
```

### Test Number: 35

__tests/radiogroup-aria-activedescendant VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      selected
                  Regular crust
                  radio button, 1 of 3
Response 2:
      selected
                  Regular crust
                  radio button, 1 of 3
```

### Test Number: 36

__tests/radiogroup-aria-activedescendant VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      Regular crust
                    selected             radio button, 1 of 3
      You are currently on a selected radio button, 1 of 3. 
Response 2:
      Regular crust
                    selected             radio button, 1 of 3
      You are currently on a selected radio button, 1 of 3. 
```

### Test Number: 37

__tests/radiogroup-aria-activedescendant VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      Thin crust
                    selected             radio button, 3 of 3
      You are currently on a selected radio button, 3 of 3. 
Response 2:
      Thin crust
                    selected             radio button, 3 of 3
      You are currently on a selected radio button, 3 of 3. 
```

### Test Number: 40

__tests/radiogroup-aria-activedescendant VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      Regular crust
                  radio button, 1 of 3             is in the 
    VoiceOver cursor             
Response 2:
      Regular crust
                  radio button, 1 of 3             has keyboard 
    focus              
```

### Test Number: 41

__tests/radiogroup-aria-activedescendant VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      Regular crust
                    selected             radio button, 1 of 3             
    is in the VoiceOver cursor             
Response 2:
      Regular crust
                    selected             radio button, 1 of 3             
    has keyboard focus              
```
#### Divergent responses from [Run 4](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/14111523694):
```diff
- Expected
+ Received

  Response 1:
        Regular crust
                      selected             radio button, 1 of 3             
      is in the VoiceOver cursor             
+       You are currently on a selected radio button, 1 of 3. 
  Response 2:
        Regular crust
                      selected             radio button, 1 of 3             
      has keyboard focus              
```


## tests/radiogroup-aria-activedescendant VoiceOver firefox


### Run Logs

* [Run #0](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/14111524141)
* [Run #1](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/14111533493)
* [Run #2](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/14111536831)
* [Run #3](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/14111716617)
* [Run #4](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/14111724018)

### Test Number: 1

__tests/radiogroup-aria-activedescendant VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      heading level 3
                  Pizza Crust
      You are currently on a heading level 3. 
      Pizza Crust
                  radio group
      Pizza Crust             You are currently in a radio group.               
      Regular crust
                  radio button, 1 of 3
      You are currently on a radio button, 1 of 3. To select this 
    option, press Control            -Option            -Space. 
Response 2:
      Regular crust
                  radio button, 1 of 3
                  Pizza Crust
                  radio group
      You are currently on a radio button, 1 of 3. To select this 
    option, press Control            -Option            -Space. 
Response 3:
      Regular crust
                  radio button, 1 of 3
      You are currently on a radio button, 1 of 3. To select this 
    option, press Control            -Option            -Space. 
```

### Test Number: 2

__tests/radiogroup-aria-activedescendant VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      end of
                  Pizza Crust
                  radio group
      Pizza Crust             You are currently in a radio group.               
      Thin crust
                  radio button, 3 of 3
      You are currently on a radio button, 3 of 3. To select this 
    option, press Control            -Option            -Space. 
Response 2:
      Regular crust
                  radio button, 1 of 3
                  Pizza Crust
                  radio group
      You are currently on a radio button, 1 of 3. To select this 
    option, press Control            -Option            -Space. 
Response 3:
      Run Test Setup
                    dimmed             button
      You are currently on a button. This item is dimmed. 
```

### Test Number: 5

__tests/radiogroup-aria-activedescendant VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      heading level 3
                  Pizza Crust
      You are currently on a heading level 3. 
      Pizza Crust
                  radio group
      Pizza Crust             You are currently in a radio group.               
      Regular crust
                    selected             radio button, 1 of 3
      You are currently on a selected radio button, 1 of 3. 
Response 2:
      Regular crust
                    selected             radio button, 1 of 3
                  Pizza Crust
                  radio group
      You are currently on a selected radio button, 1 of 3. 
Response 3:
      Regular crust
                    selected             radio button, 1 of 3
      You are currently on a selected radio button, 1 of 3. 
```

### Test Number: 6

__tests/radiogroup-aria-activedescendant VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      end of
                  Pizza Crust
                  radio group
      Pizza Crust             You are currently in a radio group.               
      Thin crust
                    selected             radio button, 3 of 3
      You are currently on a selected radio button, 3 of 3. 
Response 2:
      Thin crust
                    selected             radio button, 3 of 3
                  Pizza Crust
                  radio group
      You are currently on a selected radio button, 3 of 3. 
Response 3:
      Run Test Setup
                    dimmed             button
      You are currently on a button. This item is dimmed. 
```

### Test Number: 10

__tests/radiogroup-aria-activedescendant VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      Pizza Crust
                  radio group 
      Pizza Crust             You are currently on a radio group.               
      heading level 3
                  Pizza Crust
      You are currently on a heading level 3. 
      link
                    Navigate forwards from here
      You are currently on a link. To click this link, press 
    Control            -Option            -Space. 
Response 2:
      Leaving Radio Group Example Using aria-activedescendant. 
    Entering tab bar Tab bar, 7 tabs group.               close 
    tab             button
      Close             You are currently on a button, inside of a 
    selected tab, group. To click this button, press Control            
    -Option            -Space.               
Response 3:
        Navigate forwards from here
                  link
      You are currently on a link. To click this link, press 
    Control            -Option            -Space. 
```

### Test Number: 11

__tests/radiogroup-aria-activedescendant VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      end of
                  Pizza Crust
                  radio group 
      Pizza Crust             You are currently on a radio group.               
      link
                    Navigate backwards from here
      You are currently on a link. To click this link, press 
    Control            -Option            -Space. 
Response 2:
      Leaving Radio Group Example Using aria-activedescendant. 
    Entering toolbar.               show sidebar             
    button
      Show sidebar             You are currently on a button, 
    inside of a toolbar. To click this button, press Control            
    -Option            -Space. To navigate items on this 
    toolbar, press Control            -Option, and then Up 
    Arrow, Down Arrow, Left Arrow, or Right Arrow. To exit this 
    toolbar, press Control            -Option            -Shift            
    -Up Arrow.               
Response 3:
        Navigate backwards from here
                  link
      You are currently on a link. To click this link, press 
    Control            -Option            -Space. 
```

### Test Number: 20

__tests/radiogroup-aria-activedescendant VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      Deep dish
                  radio button, 2 of 3
      You are currently on a radio button, 2 of 3. To select this 
    option, press Control            -Option            -Space. 
Response 2:
      Deep dish
                  radio button, 2 of 3
      You are currently on a radio button, 2 of 3. To select this 
    option, press Control            -Option            -Space. 
```

### Test Number: 21

__tests/radiogroup-aria-activedescendant VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      Regular crust
                  radio button, 1 of 3
      You are currently on a radio button, 1 of 3. To select this 
    option, press Control            -Option            -Space. 
Response 2:
      Regular crust
                  radio button, 1 of 3
      You are currently on a radio button, 1 of 3. To select this 
    option, press Control            -Option            -Space. 
```

### Test Number: 22

__tests/radiogroup-aria-activedescendant VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      Deep dish
                    selected             radio button, 2 of 3
      You are currently on a selected radio button, 2 of 3. 
Response 2:
      Deep dish
                    selected             radio button, 2 of 3
      You are currently on a selected radio button, 2 of 3. 
```

### Test Number: 23

__tests/radiogroup-aria-activedescendant VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      Regular crust
                    selected             radio button, 1 of 3
      You are currently on a selected radio button, 1 of 3. 
Response 2:
      Regular crust
                    selected             radio button, 1 of 3
      You are currently on a selected radio button, 1 of 3. 
```

### Test Number: 35

__tests/radiogroup-aria-activedescendant VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      selected
                  Regular crust
                  radio button, 1 of 3
Response 2:
      selected
                  Regular crust
                  radio button, 1 of 3
```

### Test Number: 36

__tests/radiogroup-aria-activedescendant VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      Regular crust
                    selected             radio button, 1 of 3
      You are currently on a selected radio button, 1 of 3. 
Response 2:
      Regular crust
                    selected             radio button, 1 of 3
      You are currently on a selected radio button, 1 of 3. 
```

### Test Number: 37

__tests/radiogroup-aria-activedescendant VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      Thin crust
                    selected             radio button, 3 of 3
      You are currently on a selected radio button, 3 of 3. 
Response 2:
      Thin crust
                    selected             radio button, 3 of 3
      You are currently on a selected radio button, 3 of 3. 
```

### Test Number: 40

__tests/radiogroup-aria-activedescendant VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      Regular crust
                  radio button, 1 of 3             is in the 
    VoiceOver cursor             
Response 2:
      Regular crust
                  radio button, 1 of 3             has keyboard 
    focus              
```

### Test Number: 41

__tests/radiogroup-aria-activedescendant VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      Regular crust
                    selected             radio button, 1 of 3             
    is in the VoiceOver cursor             
Response 2:
      Regular crust
                    selected             radio button, 1 of 3             
    has keyboard focus              
```


## tests/radiogroup-aria-activedescendant VoiceOver safari


### Run Logs

* [Run #0](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/14111320296)
* [Run #1](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/14111320298)
* [Run #2](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/14111320330)
* [Run #3](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/14111320293)
* [Run #4](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/14111320313)

### Test Number: 1

__tests/radiogroup-aria-activedescendant VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      heading level 3
                  Pizza Crust
      You are currently on a heading level 3. 
      Pizza Crust
                  radio group
      Pizza Crust             You are currently in a radio group.               
      Regular crust
                  radio button, 1 of 3
      You are currently on a radio button, 1 of 3. To select this 
    option, press Control            -Option            -Space. 
Response 2:
      Regular crust
                  radio button, 1 of 3
                  Pizza Crust
                  radio group
      You are currently on a radio button, 1 of 3. To select this 
    option, press Control            -Option            -Space. 
Response 3:
      Regular crust
                  radio button, 1 of 3
      You are currently on a radio button, 1 of 3. To select this 
    option, press Control            -Option            -Space. 
```

### Test Number: 2

__tests/radiogroup-aria-activedescendant VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      end of
                  Pizza Crust
                  radio group
      Pizza Crust             You are currently in a radio group.               
      Thin crust
                  radio button, 3 of 3
      You are currently on a radio button, 3 of 3. To select this 
    option, press Control            -Option            -Space. 
Response 2:
      Regular crust
                  radio button, 1 of 3
                  Pizza Crust
                  radio group
      You are currently on a radio button, 1 of 3. To select this 
    option, press Control            -Option            -Space. 
Response 3:
      Run Test Setup
                    dimmed             button
      You are currently on a button. This item is dimmed. 
```
#### Divergent responses from [Run 0](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/14111320296):
```diff
- Expected
+ Received

  Response 1:
+       link
+                     Navigate backwards from here
        end of
                    Pizza Crust
                    radio group
        Pizza Crust             You are currently in a radio group.               
        Thin crust
                    radio button, 3 of 3
        You are currently on a radio button, 3 of 3. To select this 
      option, press Control            -Option            -Space. 
  Response 2:
        Regular crust
                    radio button, 1 of 3
                    Pizza Crust
                    radio group
        You are currently on a radio button, 1 of 3. To select this 
      option, press Control            -Option            -Space. 
  Response 3:
        Run Test Setup
                      dimmed             button
        You are currently on a button. This item is dimmed. 
```

### Test Number: 5

__tests/radiogroup-aria-activedescendant VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      heading level 3
                  Pizza Crust
      You are currently on a heading level 3. 
      Pizza Crust
                  radio group
      Pizza Crust             You are currently in a radio group.               
      Regular crust
                    selected             radio button, 1 of 3
      You are currently on a selected radio button, 1 of 3. 
Response 2:
      Regular crust
                    selected             radio button, 1 of 3
                  Pizza Crust
                  radio group
      You are currently on a selected radio button, 1 of 3. 
Response 3:
      Regular crust
                    selected             radio button, 1 of 3
      You are currently on a selected radio button, 1 of 3. 
```

### Test Number: 6

__tests/radiogroup-aria-activedescendant VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      end of
                  Pizza Crust
                  radio group
      Pizza Crust             You are currently in a radio group.               
      Thin crust
                    selected             radio button, 3 of 3
      You are currently on a selected radio button, 3 of 3. 
Response 2:
      Thin crust
                    selected             radio button, 3 of 3
                  Pizza Crust
                  radio group
      You are currently on a selected radio button, 3 of 3. 
Response 3:
      Run Test Setup
                    dimmed             button
      You are currently on a button. This item is dimmed. 
```

### Test Number: 10

__tests/radiogroup-aria-activedescendant VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      Pizza Crust
                  radio group 
      Pizza Crust             You are currently on a radio group.               
      heading level 3
                  Pizza Crust
      You are currently on a heading level 3. 
      link
                    Navigate forwards from here
      You are currently on a link. To click this link, press 
    Control            -Option            -Space. 
Response 2:
      Leaving Radio Group Example Using aria-activedescendant. 
    Entering tab bar Tab bar, 7 tabs group.               close 
    tab             button
      Close             You are currently on a button, inside of a 
    selected tab, group. To click this button, press Control            
    -Option            -Space.               
Response 3:
        Navigate forwards from here
                  link
      You are currently on a link. To click this link, press 
    Control            -Option            -Space. 
```

### Test Number: 11

__tests/radiogroup-aria-activedescendant VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      end of
                  Pizza Crust
                  radio group 
      Pizza Crust             You are currently on a radio group.               
      link
                    Navigate backwards from here
      You are currently on a link. To click this link, press 
    Control            -Option            -Space. 
Response 2:
      Leaving Radio Group Example Using aria-activedescendant. 
    Entering toolbar.               show sidebar             
    button
      Show sidebar             You are currently on a button, 
    inside of a toolbar. To click this button, press Control            
    -Option            -Space. To navigate items on this 
    toolbar, press Control            -Option, and then Up 
    Arrow, Down Arrow, Left Arrow, or Right Arrow. To exit this 
    toolbar, press Control            -Option            -Shift            
    -Up Arrow.               
Response 3:
        Navigate backwards from here
                  link
      You are currently on a link. To click this link, press 
    Control            -Option            -Space. 
```

### Test Number: 20

__tests/radiogroup-aria-activedescendant VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      Deep dish
                  radio button, 2 of 3
      You are currently on a radio button, 2 of 3. To select this 
    option, press Control            -Option            -Space. 
Response 2:
      Deep dish
                  radio button, 2 of 3
      You are currently on a radio button, 2 of 3. To select this 
    option, press Control            -Option            -Space. 
```

### Test Number: 21

__tests/radiogroup-aria-activedescendant VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      Regular crust
                  radio button, 1 of 3
      You are currently on a radio button, 1 of 3. To select this 
    option, press Control            -Option            -Space. 
Response 2:
      Regular crust
                  radio button, 1 of 3
      You are currently on a radio button, 1 of 3. To select this 
    option, press Control            -Option            -Space. 
```

### Test Number: 22

__tests/radiogroup-aria-activedescendant VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      Deep dish
                    selected             radio button, 2 of 3
      You are currently on a selected radio button, 2 of 3. 
Response 2:
      Deep dish
                    selected             radio button, 2 of 3
      You are currently on a selected radio button, 2 of 3. 
```

### Test Number: 23

__tests/radiogroup-aria-activedescendant VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      Regular crust
                    selected             radio button, 1 of 3
      You are currently on a selected radio button, 1 of 3. 
Response 2:
      Regular crust
                    selected             radio button, 1 of 3
      You are currently on a selected radio button, 1 of 3. 
```

### Test Number: 35

__tests/radiogroup-aria-activedescendant VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      selected
                  Regular crust
                  radio button, 1 of 3
Response 2:
      selected
                  Regular crust
                  radio button, 1 of 3
```

### Test Number: 36

__tests/radiogroup-aria-activedescendant VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      Regular crust
                    selected             radio button, 1 of 3
      You are currently on a selected radio button, 1 of 3. 
Response 2:
      Regular crust
                    selected             radio button, 1 of 3
      You are currently on a selected radio button, 1 of 3. 
```

### Test Number: 37

__tests/radiogroup-aria-activedescendant VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      Thin crust
                    selected             radio button, 3 of 3
      You are currently on a selected radio button, 3 of 3. 
Response 2:
      Thin crust
                    selected             radio button, 3 of 3
      You are currently on a selected radio button, 3 of 3. 
```

### Test Number: 40

__tests/radiogroup-aria-activedescendant VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      Regular crust
                  radio button, 1 of 3             is in the 
    VoiceOver cursor             
Response 2:
      Regular crust
                  radio button, 1 of 3             has keyboard 
    focus              
```

### Test Number: 41

__tests/radiogroup-aria-activedescendant VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      Regular crust
                    selected             radio button, 1 of 3             
    is in the VoiceOver cursor             
Response 2:
      Regular crust
                    selected             radio button, 1 of 3             
    has keyboard focus              
```
#### Divergent responses from [Run 3](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/14111320293):
```diff
- Expected
+ Received

  Response 1:
        Regular crust
                      selected             radio button, 1 of 3             
      is in the VoiceOver cursor             
+       You are currently on a selected radio button, 1 of 3. 
  Response 2:
        Regular crust
                      selected             radio button, 1 of 3             
      has keyboard focus              
```
#### Divergent responses from [Run 4](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/14111320313):
```diff
- Expected
+ Received

  Response 1:
        Regular crust
                      selected             radio button, 1 of 3             
      is in the VoiceOver cursor             
+       You are currently on a selected radio button, 1 of 3. 
  Response 2:
        Regular crust
                      selected             radio button, 1 of 3             
      has keyboard focus              
```

