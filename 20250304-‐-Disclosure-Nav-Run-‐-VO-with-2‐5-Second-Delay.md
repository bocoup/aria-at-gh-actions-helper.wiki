# Stress Test Run - Completed 2025-03-05T00:14:17.328Z

* __Total Tests:__ 210
* __Total Unequal %:__ 16.19%
* __Number of runs per combo:__ 5
* __Maximum possible "Unequal %" based on number of runs:__ 80.00%
* __Test Plans:__

  * tests/disclosure-navigation

* __Test Matrix:__

  * voiceover-test.yml
    * safari
    * chrome
    * firefox

## Summary by Test Plan

| Test Plan | Total Tests | Unequal Responses | Unequal % |
| --- | --- | --- | --- |
| tests/disclosure-navigation | 210 | 34 | 16.19% |

## Summary by AT

| AT | Total Tests | Unequal Responses | Unequal % |
| --- | --- | --- | --- |
| VoiceOver | 210 | 34 | 16.19% |

## Summary by Browser

| Browser | Total Tests | Unequal Responses | Unequal % |
| --- | --- | --- | --- |
| safari | 70 | 13 | 18.57% |
| chrome | 70 | 11 | 15.71% |
| firefox | 70 | 10 | 14.29% |

## Summary by All

| Test Plan | AT | Browser | Total Tests | Unequal Responses | Unequal % | Heading Link |
| --- | --- | --- | --- | --- | --- | --- |
| tests/disclosure-navigation | VoiceOver | chrome | 70 | 11 | 15.71% | [#](#testsdisclosure-navigation-voiceover-chrome) |
| tests/disclosure-navigation | VoiceOver | firefox | 70 | 10 | 14.29% | [#](#testsdisclosure-navigation-voiceover-firefox) |
| tests/disclosure-navigation | VoiceOver | safari | 70 | 13 | 18.57% | [#](#testsdisclosure-navigation-voiceover-safari) |

## tests/disclosure-navigation VoiceOver chrome


### Run Logs

* [Run #0](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061813)
* [Run #1](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061995)
* [Run #2](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061996)
* [Run #3](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665204597)
* [Run #4](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665206791)

### Test Number: 3

__tests/disclosure-navigation VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      Mythical University
                  navigation
      Mythical University             You are currently in a 
    navigation.               
       list 3 items
      You are currently in a list. 
      About
                    collapsed             button             1 of 
    3
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 2:
      About
                    collapsed             button             list 
    3 items
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      About
                    collapsed             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 4:
      About
                    collapsed             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
```

### Test Number: 6

__tests/disclosure-navigation VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
       end of
                  Mythical University
                  navigation
      Mythical University             You are currently in a 
    navigation.               
       end of list
      You are currently in a list. 
      Academics
                    collapsed             button             3 of 
    3
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 2:
      Academics
                    collapsed             button             list 
    3 items
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      Academics
                    collapsed             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 4:
      Run Test Setup
                    dimmed             button
      You are currently on a button. This item is dimmed. 
```

### Test Number: 9

__tests/disclosure-navigation VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      Mythical University
                  navigation
      Mythical University             You are currently in a 
    navigation.               
       list 3 items
      You are currently in a list. 
      About
                    expanded             button             1 of 3
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 2:
      About
                    expanded             button             list 3 
    items
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      About
      About
                    collapsed             button 
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 4:
      About
      About
                    collapsed             button 
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
```
#### Divergent responses from [Run 3](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665204597):
```diff
- Expected
+ Received

  Response 1:
        Mythical University
                    navigation
        Mythical University             You are currently in a 
      navigation.               
         list 3 items
        You are currently in a list. 
        About
                      expanded             button             1 of 3
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 2:
        About
                      expanded             button             list 3 
      items
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 3:
        About
        About
                      collapsed             button 
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 4:
        About
-       About
-                     collapsed             button 
+                     collapsed             button
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
```

### Test Number: 12

__tests/disclosure-navigation VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
       end of
                  Mythical University
                  navigation
      Mythical University             You are currently in a 
    navigation.               
       end of list
      You are currently in a list. 
      Academics
                    expanded             button             3 of 3
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 2:
      Academics
                    expanded             button             list 3 
    items
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      Academics
      Academics
                    collapsed             button 
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 4:
      Run Test Setup
                    dimmed             button
      You are currently on a button. This item is dimmed. 
```

### Test Number: 35

__tests/disclosure-navigation VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      About
                    collapsed             button             is in 
    the VoiceOver cursor             
Response 2:
      About
                    collapsed             button             has 
    keyboard focus              
```

### Test Number: 38

__tests/disclosure-navigation VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      About
                    collapsed             button             is in 
    the VoiceOver cursor             
Response 2:
      About
                    expanded             button             has 
    keyboard focus              
```

### Test Number: 41

__tests/disclosure-navigation VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      About
      About
                    expanded             button 
Response 2:
      About
      About
                    expanded             button 
Response 3:
      About
      About
                    expanded             button 
```

### Test Number: 44

__tests/disclosure-navigation VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      About
      About
                    collapsed             button 
Response 2:
      About
      About
                    collapsed             button 
Response 3:
      About
      About
                    collapsed             button 
```

### Test Number: 50

__tests/disclosure-navigation VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
       list 4 items             level 2
      You are currently in a list. 
      current page             link
                    Overview
                  1 of 4
      You are currently on a link. To click this link, press 
    Control            -Option            -Space. 
Response 2:
      Admissions
                    collapsed             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      , 
      About
                    collapsed             button 
      You are currently on a button. This item is dimmed. 
Response 4:
      current page             link
                    Overview
                  list 4 items             level 2
      You are currently on a link. To click this link, press 
    Control            -Option            -Space. 
```
#### Divergent responses from [Run 1](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061995):
```diff
- Expected
+ Received

  Response 1:
-        list 4 items             level 2
-       You are currently in a list. 
-       current page             link
-                     Overview
-                   1 of 4
-       You are currently on a link. To click this link, press 
+       Admissions
+                     collapsed             button             2 of 
+     3
+       You are currently on a button. To click this button, press 
+     Control            -Option            -Space. 
+       Academics
+                     collapsed             button             3 of 
+     3
+       You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 2:
        Admissions
                      collapsed             button
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 3:
        , 
        About
                      collapsed             button 
        You are currently on a button. This item is dimmed. 
  Response 4:
        current page             link
                      Overview
                    list 4 items             level 2
        You are currently on a link. To click this link, press 
      Control            -Option            -Space. 
```
#### Divergent responses from [Run 4](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665206791):
```diff
- Expected
+ Received

  Response 1:
-        list 4 items             level 2
-       You are currently in a list. 
-       current page             link
-                     Overview
-                   1 of 4
-       You are currently on a link. To click this link, press 
+       Admissions
+                     collapsed             button             2 of 
+     3
+       You are currently on a button. To click this button, press 
+     Control            -Option            -Space. 
+       Academics
+                     collapsed             button             3 of 
+     3
+       You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 2:
        Admissions
                      collapsed             button
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 3:
        , 
        About
                      collapsed             button 
        You are currently on a button. This item is dimmed. 
  Response 4:
        current page             link
                      Overview
                    list 4 items             level 2
        You are currently on a link. To click this link, press 
      Control            -Option            -Space. 
```

### Test Number: 53

__tests/disclosure-navigation VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      Button not found
Response 2:
      list 4 items             level 2
      You are currently on a list. To move between items in this 
    list, press Control            -Option            -Right 
    Arrow or Control            -Option            -Left Arrow. 
      About
                    expanded             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      About
                    expanded             button             list 3 
    items
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
```
#### Divergent responses from [Run 2](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061996):
```diff
- Expected
+ Received

  Response 1:
-       Button not found
+       About
+       About
+       About
+                     collapsed             button 
+       You are currently on a button. To click this button, press 
+     Control            -Option            -Space. 
  Response 2:
        list 4 items             level 2
        You are currently on a list. To move between items in this 
      list, press Control            -Option            -Right 
      Arrow or Control            -Option            -Left Arrow. 
        About
                      expanded             button
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 3:
        About
                      expanded             button             list 3 
      items
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
```

### Test Number: 56

__tests/disclosure-navigation VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      About
                    collapsed             button             1 of 
    3
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
      list 3 items
      You are currently on a list. To move between items in this 
    list, press Control            -Option            -Right 
    Arrow or Control            -Option            -Left Arrow. 
Response 2:
      About
                    expanded             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      , 
                    no action available 
      You are currently on a button. This item is dimmed. 
```
#### Divergent responses from [Run 1](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061995):
```diff
- Expected
+ Received

  Response 1:
-       About
-                     collapsed             button             1 of 
-     3
-       You are currently on a button. To click this button, press 
+        end of list             1 of 3
+       You are currently in a list. 
+       link
+                     Campus Tours
+                   4 of 4
+       You are currently on a link. To click this link, press 
      Control            -Option            -Space. 
-       list 3 items
-       You are currently on a list. To move between items in this 
-     list, press Control            -Option            -Right 
-     Arrow or Control            -Option            -Left Arrow. 
  Response 2:
        About
                      expanded             button
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 3:
        , 
                      no action available 
        You are currently on a button. This item is dimmed. 
```
#### Divergent responses from [Run 3](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665204597):
```diff
- Expected
+ Received

  Response 1:
-       About
-                     collapsed             button             1 of 
-     3
-       You are currently on a button. To click this button, press 
+        end of list             1 of 3
+       You are currently in a list. 
+       link
+                     Campus Tours
+                   4 of 4
+       You are currently on a link. To click this link, press 
      Control            -Option            -Space. 
-       list 3 items
-       You are currently on a list. To move between items in this 
-     list, press Control            -Option            -Right 
-     Arrow or Control            -Option            -Left Arrow. 
  Response 2:
        About
                      expanded             button
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 3:
        , 
                      no action available 
        You are currently on a button. This item is dimmed. 
```

### Test Number: 59

__tests/disclosure-navigation VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      end of list
      You are currently on a list. To move between items in this 
    list, press Control            -Option            -Right 
    Arrow or Control            -Option            -Left Arrow. 
      Admissions
                    collapsed             button             2 of 
    3
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 2:
      Admissions
                    collapsed             button             list 
    3 items
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      Admissions
                    collapsed             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 4:
      Admissions
                    collapsed             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
```
#### Divergent responses from [Run 2](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061996):
```diff
- Expected
+ Received

  Response 1:
-       end of list
-       You are currently on a list. To move between items in this 
-     list, press Control            -Option            -Right 
-     Arrow or Control            -Option            -Left Arrow. 
-       Admissions
-                     collapsed             button             2 of 
-     3
-       You are currently on a button. To click this button, press 
-     Control            -Option            -Space. 
+       heading level 1
+                   Example Disclosure Navigation Menu
+       You are currently on a heading level 1. 
+       The following example demonstrates using the 
+       You are currently on a selectable text. 
  Response 2:
        Admissions
                      collapsed             button             list 
      3 items
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 3:
        Admissions
                      collapsed             button
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 4:
        Admissions
                      collapsed             button
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
```
#### Divergent responses from [Run 4](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665206791):
```diff
- Expected
+ Received

  Response 1:
-       end of list
-       You are currently on a list. To move between items in this 
-     list, press Control            -Option            -Right 
-     Arrow or Control            -Option            -Left Arrow. 
-       Admissions
-                     collapsed             button             2 of 
-     3
-       You are currently on a button. To click this button, press 
-     Control            -Option            -Space. 
+       heading level 1
+                   Example Disclosure Navigation Menu
+       You are currently on a heading level 1. 
+       The following example demonstrates using the 
+       You are currently on a selectable text. 
  Response 2:
        Admissions
                      collapsed             button             list 
      3 items
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 3:
        Admissions
                      collapsed             button
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 4:
        Admissions
                      collapsed             button
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
```

### Test Number: 62

__tests/disclosure-navigation VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
      About
                    collapsed             button             list 
    3 items
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
```
#### Divergent responses from [Run 0](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061813):
```diff
- Expected
+ Received

  Response 1:
        About
-                     collapsed             button             list 
-     3 items
+       About
+       About
+                     collapsed             button 
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
```
#### Divergent responses from [Run 1](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061995):
```diff
- Expected
+ Received

  Response 1:
        About
-                     collapsed             button             list 
-     3 items
+       About
+       About
+                     collapsed             button 
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
```

### Test Number: 65

__tests/disclosure-navigation VoiceOver chrome__
#### Most Common Responses:
```
Response 1:
Response 2:
      
```
#### Divergent responses from [Run 1](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061995):
```diff
- Expected
+ Received

  Response 1:
  Response 2:
-       
+       main
+                   Mythical University sample page content
+                   region
+       Mythical University sample page content             You are 
+     currently on a region.               
```


## tests/disclosure-navigation VoiceOver firefox


### Run Logs

* [Run #0](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665206939)
* [Run #1](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665215921)
* [Run #2](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665217512)
* [Run #3](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665340919)
* [Run #4](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665341390)

### Test Number: 3

__tests/disclosure-navigation VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      Mythical University
                  navigation
      Mythical University             You are currently in a 
    navigation.               
       list 3 items
      You are currently in a list. 
      About
                    collapsed             button             1 of 
    3
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 2:
      About
                    collapsed             button             list 
    3 items
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      About
                    collapsed             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 4:
      About
                    collapsed             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
```

### Test Number: 6

__tests/disclosure-navigation VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
       end of
                  Mythical University
                  navigation
      Mythical University             You are currently in a 
    navigation.               
       end of list
      You are currently in a list. 
      Academics
                    collapsed             button             3 of 
    3
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 2:
      Academics
                    collapsed             button             list 
    3 items
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      Academics
                    collapsed             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 4:
      Run Test Setup
                    dimmed             button
      You are currently on a button. This item is dimmed. 
```
#### Divergent responses from [Run 0](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665206939):
```diff
- Expected
+ Received

  Response 1:
         end of
                    Mythical University
                    navigation
        Mythical University             You are currently in a 
      navigation.               
         end of list
        You are currently in a list. 
        Academics
                      collapsed             button             3 of 
      3
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 2:
-       Academics
-                     collapsed             button             list 
-     3 items
-       You are currently on a button. To click this button, press 
-     Control            -Option            -Space. 
  Response 3:
        Academics
                      collapsed             button
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 4:
        Run Test Setup
                      dimmed             button
        You are currently on a button. This item is dimmed. 
```

### Test Number: 9

__tests/disclosure-navigation VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      Mythical University
                  navigation
      Mythical University             You are currently in a 
    navigation.               
       list 3 items
      You are currently in a list. 
      About
                    expanded             button             1 of 3
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 2:
      About
                    expanded             button             list 3 
    items
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      About
      About
                    collapsed             button 
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 4:
      About
      About
                    collapsed             button 
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
```
#### Divergent responses from [Run 4](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665341390):
```diff
- Expected
+ Received

  Response 1:
        Mythical University
                    navigation
        Mythical University             You are currently in a 
      navigation.               
         list 3 items
        You are currently in a list. 
        About
                      expanded             button             1 of 3
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 2:
-       About
-                     expanded             button             list 3 
-     items
-       You are currently on a button. To click this button, press 
-     Control            -Option            -Space. 
  Response 3:
        About
        About
                      collapsed             button 
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 4:
        About
        About
                      collapsed             button 
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
```

### Test Number: 12

__tests/disclosure-navigation VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
       end of
                  Mythical University
                  navigation
      Mythical University             You are currently in a 
    navigation.               
       end of list
      You are currently in a list. 
      Academics
                    expanded             button             3 of 3
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 2:
      Academics
                    expanded             button             list 3 
    items
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      Academics
      Academics
                    collapsed             button 
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 4:
      Run Test Setup
                    dimmed             button
      You are currently on a button. This item is dimmed. 
```
#### Divergent responses from [Run 1](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665215921):
```diff
- Expected
+ Received

  Response 1:
         end of
                    Mythical University
                    navigation
        Mythical University             You are currently in a 
      navigation.               
         end of list
        You are currently in a list. 
        Academics
                      expanded             button             3 of 3
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 2:
        Academics
-                     expanded             button             list 3 
-     items
+                     collapsed             button             list 
+     3 items
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 3:
-       Academics
-       Academics
-                     collapsed             button 
-       You are currently on a button. To click this button, press 
-     Control            -Option            -Space. 
+       Button not found
  Response 4:
        Run Test Setup
                      dimmed             button
        You are currently on a button. This item is dimmed. 
```
#### Divergent responses from [Run 2](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665217512):
```diff
- Expected
+ Received

  Response 1:
         end of
                    Mythical University
                    navigation
        Mythical University             You are currently in a 
      navigation.               
         end of list
        You are currently in a list. 
        Academics
                      expanded             button             3 of 3
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 2:
        Academics
                      expanded             button             list 3 
      items
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 3:
-       Academics
-       Academics
-                     collapsed             button 
-       You are currently on a button. To click this button, press 
-     Control            -Option            -Space. 
+       Button not found
  Response 4:
        Run Test Setup
                      dimmed             button
        You are currently on a button. This item is dimmed. 
```

### Test Number: 35

__tests/disclosure-navigation VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      About
                    collapsed             button             is in 
    the VoiceOver cursor             
Response 2:
      About
                    collapsed             button             has 
    keyboard focus              
```

### Test Number: 38

__tests/disclosure-navigation VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      About
                    collapsed             button             is in 
    the VoiceOver cursor             
Response 2:
      About
                    expanded             button             has 
    keyboard focus              
```

### Test Number: 41

__tests/disclosure-navigation VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      About
      About
                    expanded             button 
Response 2:
      About
      About
                    expanded             button 
Response 3:
      About
      About
                    expanded             button 
```

### Test Number: 44

__tests/disclosure-navigation VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      About
      About
                    collapsed             button 
Response 2:
      About
      About
                    collapsed             button 
Response 3:
      About
      About
                    collapsed             button 
```

### Test Number: 50

__tests/disclosure-navigation VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      Admissions
                    collapsed             button             2 of 
    3
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
      Academics
                    collapsed             button             3 of 
    3
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 2:
      Admissions
                    collapsed             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      , 
      About
                    collapsed             button 
      You are currently on a button. This item is dimmed. 
Response 4:
      current page             link
                    Overview
                  list 4 items             level 2
      You are currently on a link. To click this link, press 
    Control            -Option            -Space. 
```

### Test Number: 53

__tests/disclosure-navigation VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      Button not found
Response 2:
      list 4 items             level 2
      You are currently on a list. To move between items in this 
    list, press Control            -Option            -Right 
    Arrow or Control            -Option            -Left Arrow. 
      About
                    expanded             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      About
                    expanded             button             list 3 
    items
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
```
#### Divergent responses from [Run 0](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665206939):
```diff
- Expected
+ Received

  Response 1:
-       Button not found
+       About
+       About
+       About
+                     collapsed             button 
+       You are currently on a button. To click this button, press 
+     Control            -Option            -Space. 
  Response 2:
        list 4 items             level 2
        You are currently on a list. To move between items in this 
      list, press Control            -Option            -Right 
      Arrow or Control            -Option            -Left Arrow. 
        About
                      expanded             button
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 3:
        About
                      expanded             button             list 3 
      items
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
```

### Test Number: 56

__tests/disclosure-navigation VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      About
                    collapsed             button             1 of 
    3
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
      list 3 items
      You are currently on a list. To move between items in this 
    list, press Control            -Option            -Right 
    Arrow or Control            -Option            -Left Arrow. 
Response 2:
      About
                    expanded             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      , 
                    no action available 
      You are currently on a button. This item is dimmed. 
```
#### Divergent responses from [Run 0](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665206939):
```diff
- Expected
+ Received

  Response 1:
-       About
-                     collapsed             button             1 of 
-     3
-       You are currently on a button. To click this button, press 
+        end of list             1 of 3
+       You are currently in a list. 
+       link
+                     Campus Tours
+                   4 of 4
+       You are currently on a link. To click this link, press 
      Control            -Option            -Space. 
-       list 3 items
-       You are currently on a list. To move between items in this 
-     list, press Control            -Option            -Right 
-     Arrow or Control            -Option            -Left Arrow. 
  Response 2:
        About
                      expanded             button
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 3:
        , 
                      no action available 
        You are currently on a button. This item is dimmed. 
```
#### Divergent responses from [Run 1](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665215921):
```diff
- Expected
+ Received

  Response 1:
        About
                      collapsed             button             1 of 
      3
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
        list 3 items
        You are currently on a list. To move between items in this 
      list, press Control            -Option            -Right 
      Arrow or Control            -Option            -Left Arrow. 
  Response 2:
-       About
-                     expanded             button
-       You are currently on a button. To click this button, press 
-     Control            -Option            -Space. 
  Response 3:
-       , 
-                     no action available 
-       You are currently on a button. This item is dimmed. 
+         Navigate forwards from here
+                   link
+       You are currently on a link. To click this link, press 
+     Control            -Option            -Space. 
```

### Test Number: 59

__tests/disclosure-navigation VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      heading level 1
                  Example Disclosure Navigation Menu
      You are currently on a heading level 1. 
      The following example demonstrates using the 
      You are currently on a selectable text. 
Response 2:
      Admissions
                    collapsed             button             list 
    3 items
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      Admissions
                    collapsed             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 4:
      Admissions
                    collapsed             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
```
#### Divergent responses from [Run 4](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665341390):
```diff
- Expected
+ Received

  Response 1:
-       heading level 1
-                   Example Disclosure Navigation Menu
-       You are currently on a heading level 1. 
-       The following example demonstrates using the 
-       You are currently on a selectable text. 
+       end of list
+       You are currently on a list. To move between items in this 
+     list, press Control            -Option            -Right 
+     Arrow or Control            -Option            -Left Arrow. 
+       Admissions
+                     collapsed             button             2 of 
+     3
+       You are currently on a button. To click this button, press 
+     Control            -Option            -Space. 
  Response 2:
        Admissions
                      collapsed             button             list 
      3 items
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 3:
        Admissions
                      collapsed             button
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 4:
        Admissions
                      collapsed             button
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
```

### Test Number: 62

__tests/disclosure-navigation VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
      About
                    collapsed             button             list 
    3 items
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
```
#### Divergent responses from [Run 0](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665206939):
```diff
- Expected
+ Received

  Response 1:
        About
+       About
                      collapsed             button             list 
      3 items
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
```
#### Divergent responses from [Run 3](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665340919):
```diff
- Expected
+ Received

  Response 1:
        About
+       About
                      collapsed             button             list 
      3 items
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
```

### Test Number: 65

__tests/disclosure-navigation VoiceOver firefox__
#### Most Common Responses:
```
Response 1:
Response 2:
      
```


## tests/disclosure-navigation VoiceOver safari


### Run Logs

* [Run #0](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061804)
* [Run #1](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061793)
* [Run #2](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061802)
* [Run #3](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061819)
* [Run #4](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061803)

### Test Number: 3

__tests/disclosure-navigation VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      Mythical University
                  navigation
      Mythical University             You are currently in a 
    navigation.               
       list 3 items
      You are currently in a list. 
      About
                    collapsed             button             1 of 
    3
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 2:
      About
                    collapsed             button             list 
    3 items
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      About
                    collapsed             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 4:
      About
                    collapsed             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
```

### Test Number: 6

__tests/disclosure-navigation VoiceOver safari__
#### Most Common Responses:
```
Response 1:
       end of
                  Mythical University
                  navigation
      Mythical University             You are currently in a 
    navigation.               
       end of list
      You are currently in a list. 
      Academics
                    collapsed             button             3 of 
    3
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 2:
      Academics
                    collapsed             button             list 
    3 items
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      Academics
                    collapsed             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 4:
      Run Test Setup
                    dimmed             button
      You are currently on a button. This item is dimmed. 
```
#### Divergent responses from [Run 3](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061819):
```diff
- Expected
+ Received

  Response 1:
         end of
                    Mythical University
                    navigation
        Mythical University             You are currently in a 
      navigation.               
         end of list
        You are currently in a list. 
        Academics
                      collapsed             button             3 of 
      3
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 2:
-       Academics
-                     collapsed             button             list 
-     3 items
-       You are currently on a button. To click this button, press 
-     Control            -Option            -Space. 
  Response 3:
        Academics
                      collapsed             button
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 4:
        Run Test Setup
                      dimmed             button
        You are currently on a button. This item is dimmed. 
```

### Test Number: 9

__tests/disclosure-navigation VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      Mythical University
                  navigation
      Mythical University             You are currently in a 
    navigation.               
       list 3 items
      You are currently in a list. 
      About
                    expanded             button             1 of 3
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 2:
      About
                    expanded             button             list 3 
    items
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      About
      About
                    collapsed             button 
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 4:
      About
      About
                    collapsed             button 
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
```
#### Divergent responses from [Run 3](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061819):
```diff
- Expected
+ Received

  Response 1:
        Mythical University
                    navigation
        Mythical University             You are currently in a 
      navigation.               
         list 3 items
        You are currently in a list. 
        About
                      expanded             button             1 of 3
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 2:
        About
-                     expanded             button             list 3 
-     items
+                     collapsed             button             list 
+     3 items
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 3:
        About
        About
                      collapsed             button 
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 4:
        About
-       About
-                     collapsed             button 
+                     collapsed             button
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
```

### Test Number: 12

__tests/disclosure-navigation VoiceOver safari__
#### Most Common Responses:
```
Response 1:
       end of
                  Mythical University
                  navigation
      Mythical University             You are currently in a 
    navigation.               
       end of list
      You are currently in a list. 
      Academics
                    expanded             button             3 of 3
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 2:
      Academics
                    expanded             button             list 3 
    items
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      Academics
      Academics
                    collapsed             button 
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 4:
      Run Test Setup
                    dimmed             button
      You are currently on a button. This item is dimmed. 
```
#### Divergent responses from [Run 0](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061804):
```diff
- Expected
+ Received

  Response 1:
         end of
                    Mythical University
                    navigation
        Mythical University             You are currently in a 
      navigation.               
         end of list
        You are currently in a list. 
        Academics
                      expanded             button             3 of 3
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 2:
-       Academics
-                     expanded             button             list 3 
-     items
-       You are currently on a button. To click this button, press 
-     Control            -Option            -Space. 
  Response 3:
        Academics
        Academics
                      collapsed             button 
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 4:
        Run Test Setup
                      dimmed             button
        You are currently on a button. This item is dimmed. 
```
#### Divergent responses from [Run 3](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061819):
```diff
- Expected
+ Received

  Response 1:
         end of
                    Mythical University
                    navigation
        Mythical University             You are currently in a 
      navigation.               
         end of list
        You are currently in a list. 
        Academics
                      expanded             button             3 of 3
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 2:
        Academics
                      expanded             button             list 3 
      items
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 3:
-       Academics
-       Academics
-                     collapsed             button 
-       You are currently on a button. To click this button, press 
-     Control            -Option            -Space. 
+       Button not found
  Response 4:
        Run Test Setup
                      dimmed             button
        You are currently on a button. This item is dimmed. 
```
#### Divergent responses from [Run 4](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061803):
```diff
- Expected
+ Received

  Response 1:
         end of
                    Mythical University
                    navigation
        Mythical University             You are currently in a 
      navigation.               
         end of list
        You are currently in a list. 
        Academics
                      expanded             button             3 of 3
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 2:
        Academics
                      expanded             button             list 3 
      items
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 3:
-       Academics
-       Academics
-                     collapsed             button 
-       You are currently on a button. To click this button, press 
-     Control            -Option            -Space. 
+       Button not found
  Response 4:
        Run Test Setup
                      dimmed             button
        You are currently on a button. This item is dimmed. 
```

### Test Number: 35

__tests/disclosure-navigation VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      About
                    collapsed             button             is in 
    the VoiceOver cursor             
Response 2:
      About
                    collapsed             button             has 
    keyboard focus              
```

### Test Number: 38

__tests/disclosure-navigation VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      About
                    collapsed             button             is in 
    the VoiceOver cursor             
Response 2:
      About
                    expanded             button             has 
    keyboard focus              
```
#### Divergent responses from [Run 0](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061804):
```diff
- Expected
+ Received

  Response 1:
        About
-                     collapsed             button             is in 
+                     expanded             button             is in 
      the VoiceOver cursor             
  Response 2:
        About
                      expanded             button             has 
      keyboard focus              
```

### Test Number: 41

__tests/disclosure-navigation VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      About
      About
                    expanded             button 
Response 2:
      About
      About
                    expanded             button 
Response 3:
      About
      About
                    expanded             button 
```

### Test Number: 44

__tests/disclosure-navigation VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      About
      About
                    collapsed             button 
Response 2:
      About
      About
                    collapsed             button 
Response 3:
      About
      About
                    collapsed             button 
```

### Test Number: 50

__tests/disclosure-navigation VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      Admissions
                    collapsed             button             2 of 
    3
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
      Academics
                    collapsed             button             3 of 
    3
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 2:
      Admissions
                    collapsed             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      , 
      About
                    collapsed             button 
      You are currently on a button. This item is dimmed. 
Response 4:
      current page             link
                    Overview
                  list 4 items             level 2
      You are currently on a link. To click this link, press 
    Control            -Option            -Space. 
```
#### Divergent responses from [Run 1](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061793):
```diff
- Expected
+ Received

  Response 1:
-       Admissions
-                     collapsed             button             2 of 
-     3
-       You are currently on a button. To click this button, press 
-     Control            -Option            -Space. 
-       Academics
-                     collapsed             button             3 of 
-     3
-       You are currently on a button. To click this button, press 
+        list 4 items             level 2
+       You are currently in a list. 
+       current page             link
+                     Overview
+                   1 of 4
+       You are currently on a link. To click this link, press 
      Control            -Option            -Space. 
  Response 2:
        Admissions
                      collapsed             button
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 3:
        , 
        About
                      collapsed             button 
        You are currently on a button. This item is dimmed. 
  Response 4:
        current page             link
                      Overview
                    list 4 items             level 2
        You are currently on a link. To click this link, press 
      Control            -Option            -Space. 
```

### Test Number: 53

__tests/disclosure-navigation VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      Button not found
Response 2:
      list 4 items             level 2
      You are currently on a list. To move between items in this 
    list, press Control            -Option            -Right 
    Arrow or Control            -Option            -Left Arrow. 
      About
                    expanded             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      About
                    expanded             button             list 3 
    items
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
```
#### Divergent responses from [Run 1](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061793):
```diff
- Expected
+ Received

  Response 1:
-       Button not found
+       About
+       About
+       About
+                     collapsed             button 
+       You are currently on a button. To click this button, press 
+     Control            -Option            -Space. 
  Response 2:
        list 4 items             level 2
        You are currently on a list. To move between items in this 
      list, press Control            -Option            -Right 
      Arrow or Control            -Option            -Left Arrow. 
        About
                      expanded             button
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 3:
        About
                      expanded             button             list 3 
      items
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
```

### Test Number: 56

__tests/disclosure-navigation VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      About
                    collapsed             button             1 of 
    3
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
      list 3 items
      You are currently on a list. To move between items in this 
    list, press Control            -Option            -Right 
    Arrow or Control            -Option            -Left Arrow. 
Response 2:
      About
                    expanded             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      , 
                    no action available 
      You are currently on a button. This item is dimmed. 
```
#### Divergent responses from [Run 0](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061804):
```diff
- Expected
+ Received

  Response 1:
-       About
-                     collapsed             button             1 of 
-     3
-       You are currently on a button. To click this button, press 
+        end of list             1 of 3
+       You are currently in a list. 
+       link
+                     Campus Tours
+                   4 of 4
+       You are currently on a link. To click this link, press 
      Control            -Option            -Space. 
-       list 3 items
-       You are currently on a list. To move between items in this 
-     list, press Control            -Option            -Right 
-     Arrow or Control            -Option            -Left Arrow. 
  Response 2:
        About
                      expanded             button
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 3:
        , 
                      no action available 
        You are currently on a button. This item is dimmed. 
```

### Test Number: 59

__tests/disclosure-navigation VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      heading level 1
                  Example Disclosure Navigation Menu
      You are currently on a heading level 1. 
      The following example demonstrates using the 
      You are currently on a selectable text. 
Response 2:
      Admissions
                    collapsed             button             list 
    3 items
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 3:
      Admissions
                    collapsed             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
Response 4:
      Admissions
                    collapsed             button
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
```
#### Divergent responses from [Run 3](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061819):
```diff
- Expected
+ Received

  Response 1:
-       heading level 1
-                   Example Disclosure Navigation Menu
-       You are currently on a heading level 1. 
-       The following example demonstrates using the 
-       You are currently on a selectable text. 
+       end of list
+       You are currently on a list. To move between items in this 
+     list, press Control            -Option            -Right 
+     Arrow or Control            -Option            -Left Arrow. 
+       Admissions
+                     collapsed             button             2 of 
+     3
+       You are currently on a button. To click this button, press 
+     Control            -Option            -Space. 
  Response 2:
        Admissions
                      collapsed             button             list 
      3 items
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 3:
        Admissions
                      collapsed             button
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
  Response 4:
        Admissions
                      collapsed             button
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
```

### Test Number: 62

__tests/disclosure-navigation VoiceOver safari__
#### Most Common Responses:
```
Response 1:
      About
      About
                    collapsed             button             list 
    3 items
      You are currently on a button. To click this button, press 
    Control            -Option            -Space. 
```
#### Divergent responses from [Run 0](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061804):
```diff
- Expected
+ Received

  Response 1:
        About
        About
-                     collapsed             button             list 
-     3 items
+       About
+                     collapsed             button 
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
```
#### Divergent responses from [Run 2](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061802):
```diff
- Expected
+ Received

  Response 1:
        About
-       About
                      collapsed             button             list 
      3 items
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
```
#### Divergent responses from [Run 4](https://github.com/ChrisC/aria-at-gh-actions-helper/actions/runs/13665061803):
```diff
- Expected
+ Received

  Response 1:
        About
        About
-                     collapsed             button             list 
-     3 items
+       About
+                     collapsed             button 
        You are currently on a button. To click this button, press 
      Control            -Option            -Space. 
```

### Test Number: 65

__tests/disclosure-navigation VoiceOver safari__
#### Most Common Responses:
```
Response 1:
Response 2:
      
```

