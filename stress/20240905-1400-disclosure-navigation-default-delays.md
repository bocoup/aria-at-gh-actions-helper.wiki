# Test plan: tests/disclosure-navigation

## Summary

| Screenreader | Browser | Runs | Unequal Responses (%) |
| ------------ | ------- | ---- | --------------------- |
| VoiceOver    | safari  | 5    | 18.67%                |
| VoiceOver    | chrome  | 5    | 33.33%                |
| VoiceOver    | firefox | 5    | 29.33%                |

## VoiceOver on chrome.

### Stats

- Total Rows: 75
- Unequal Rows: 25
- Percentage Unequal: 33.33%

### TestId 3

#### Comparison Set

```
Mythical University
            navigation
 list 3 items
About
              collapsed             button             1 of 3
You are currently on a button. To click this button, press Control            -Option            -Space. ,About
              collapsed             button             list 3 items
You are currently on a button. To click this button, press Control            -Option            -Space. ,About
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,About
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space.
```

#### Mismatches

##### Run #1

```diff
- Expected
+ Received

  Array [
    "Mythical University
-             navigation
   list 3 items
  About
                collapsed             button             1 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
                collapsed             button             list 3 items
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
  ]
```

##### Run #4

```diff
- Expected
+ Received

  Array [
    "Mythical University
-             navigation
   list 3 items
  About
                collapsed             button             1 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
                collapsed             button             list 3 items
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
  ]
```

### TestId 6

#### Comparison Set

```
 end of
 end of list
Academics
              collapsed             button             3 of 3
You are currently on a button. To click this button, press Control            -Option            -Space. ,Leaving Example Disclosure Navigation Menu. Entering toolbar.               show sidebar             button
Show sidebar             You are currently on a button, inside of a toolbar. To click this button, press Control            -Option            -Space. To navigate items on this toolbar, press Control            -Option, and then Up Arrow, Down Arrow, Left Arrow, or Right Arrow. To exit this toolbar, press Control            -Option            -Shift            -Up Arrow.               ,Run Test Setup
              dimmed             button
You are currently on a button. This item is dimmed. ,Run Test Setup
              dimmed             button
You are currently on a button. This item is dimmed.
```

#### Mismatches

##### Run #0

```diff
- Expected
+ Received

  Array [
    " end of
+             Mythical University
   end of list
  Academics
                collapsed             button             3 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "Leaving Example Disclosure Navigation Menu. Entering toolbar.               show sidebar             button
  Show sidebar             You are currently on a button, inside of a toolbar. To click this button, press Control            -Option            -Space. To navigate items on this toolbar, press Control            -Option, and then Up Arrow, Down Arrow, Left Arrow, or Right Arrow. To exit this toolbar, press Control            -Option            -Shift            -Up Arrow.               ",
    "Run Test Setup
                dimmed             button
  You are currently on a button. This item is dimmed. ",
    "Run Test Setup
                dimmed             button
  You are currently on a button. This item is dimmed. ",
  ]
```

##### Run #3

```diff
- Expected
+ Received

  Array [
    " end of
+             Mythical University
   end of list
  Academics
                collapsed             button             3 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "Leaving Example Disclosure Navigation Menu. Entering toolbar.               show sidebar             button
  Show sidebar             You are currently on a button, inside of a toolbar. To click this button, press Control            -Option            -Space. To navigate items on this toolbar, press Control            -Option, and then Up Arrow, Down Arrow, Left Arrow, or Right Arrow. To exit this toolbar, press Control            -Option            -Shift            -Up Arrow.               ",
-   "Run Test Setup
-               dimmed             button
- You are currently on a button. This item is dimmed. ",
+   "Button not found",
    "Run Test Setup
                dimmed             button
  You are currently on a button. This item is dimmed. ",
  ]
```

##### Run #4

```diff
- Expected
+ Received

  Array [
    " end of
+             Mythical University
   end of list
  Academics
                collapsed             button             3 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "Leaving Example Disclosure Navigation Menu. Entering toolbar.               show sidebar             button
  Show sidebar             You are currently on a button, inside of a toolbar. To click this button, press Control            -Option            -Space. To navigate items on this toolbar, press Control            -Option, and then Up Arrow, Down Arrow, Left Arrow, or Right Arrow. To exit this toolbar, press Control            -Option            -Shift            -Up Arrow.               ",
    "Run Test Setup
                dimmed             button
  You are currently on a button. This item is dimmed. ",
    "Run Test Setup
                dimmed             button
  You are currently on a button. This item is dimmed. ",
  ]
```

### TestId 9

#### Comparison Set

```
Mythical University
            navigation
 list 3 items
About
              expanded             button             1 of 3
You are currently on a button. To click this button, press Control            -Option            -Space. ,About
              expanded             button             list 3 items
You are currently on a button. To click this button, press Control            -Option            -Space. ,About
About
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,About
About
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space.
```

#### Mismatches

##### Run #0

```diff
- Expected
+ Received

  Array [
    "Mythical University
-             navigation
   list 3 items
  About
                expanded             button             1 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
                expanded             button             list 3 items
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
- About
-               collapsed             button
+               collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
  About
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
  ]
```

##### Run #2

```diff
- Expected
+ Received

  Array [
    "Mythical University
-             navigation
   list 3 items
  About
                expanded             button             1 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
                expanded             button             list 3 items
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
  About
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
  About
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
  ]
```

##### Run #4

```diff
- Expected
+ Received

  Array [
    "Mythical University
              navigation
   list 3 items
  About
                expanded             button             1 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
-   "About
-               expanded             button             list 3 items
- You are currently on a button. To click this button, press Control            -Option            -Space. ",
+   "",
    "About
  About
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
  About
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
  ]
```

### TestId 12

#### Comparison Set

```
 end of
 end of list
Academics
              expanded             button             3 of 3
You are currently on a button. To click this button, press Control            -Option            -Space. ,Leaving Example Disclosure Navigation Menu. Entering toolbar.               show sidebar             button
Show sidebar             You are currently on a button, inside of a toolbar. To click this button, press Control            -Option            -Space. To navigate items on this toolbar, press Control            -Option, and then Up Arrow, Down Arrow, Left Arrow, or Right Arrow. To exit this toolbar, press Control            -Option            -Shift            -Up Arrow.               ,Run Test Setup
              dimmed             button
You are currently on a button. This item is dimmed. ,Run Test Setup
              dimmed             button
You are currently on a button. This item is dimmed.
```

#### Mismatches

##### Run #1

```diff
- Expected
+ Received

  Array [
    " end of
   end of list
  Academics
                expanded             button             3 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "Leaving Example Disclosure Navigation Menu. Entering toolbar.               show sidebar             button
  Show sidebar             You are currently on a button, inside of a toolbar. To click this button, press Control            -Option            -Space. To navigate items on this toolbar, press Control            -Option, and then Up Arrow, Down Arrow, Left Arrow, or Right Arrow. To exit this toolbar, press Control            -Option            -Shift            -Up Arrow.               ",
    "Run Test Setup
                dimmed             button
  You are currently on a button. This item is dimmed. ",
-   "Run Test Setup
-               dimmed             button
- You are currently on a button. This item is dimmed. ",
+   "About
+               collapsed             button
+ You are currently on a button. To click this button, press Control            -Option            -Space. ",
  ]
```

##### Run #2

```diff
- Expected
+ Received

  Array [
    " end of
   end of list
  Academics
                expanded             button             3 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "Leaving Example Disclosure Navigation Menu. Entering toolbar.               show sidebar             button
  Show sidebar             You are currently on a button, inside of a toolbar. To click this button, press Control            -Option            -Space. To navigate items on this toolbar, press Control            -Option, and then Up Arrow, Down Arrow, Left Arrow, or Right Arrow. To exit this toolbar, press Control            -Option            -Shift            -Up Arrow.               ",
    "Run Test Setup
                dimmed             button
  You are currently on a button. This item is dimmed. ",
-   "Run Test Setup
-               dimmed             button
- You are currently on a button. This item is dimmed. ",
+   "Form element not found",
  ]
```

##### Run #3

```diff
- Expected
+ Received

  Array [
    " end of
+             Mythical University
   end of list
  Academics
                expanded             button             3 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "Leaving Example Disclosure Navigation Menu. Entering toolbar.               show sidebar             button
  Show sidebar             You are currently on a button, inside of a toolbar. To click this button, press Control            -Option            -Space. To navigate items on this toolbar, press Control            -Option, and then Up Arrow, Down Arrow, Left Arrow, or Right Arrow. To exit this toolbar, press Control            -Option            -Shift            -Up Arrow.               ",
    "Run Test Setup
                dimmed             button
  You are currently on a button. This item is dimmed. ",
    "Run Test Setup
                dimmed             button
  You are currently on a button. This item is dimmed. ",
  ]
```

### TestId 35

#### Comparison Set

```
About
              collapsed             button             is in the VoiceOver cursor             ,About
              collapsed             button             has keyboard focus
```

#### Mismatches

### TestId 38

#### Comparison Set

```
About
              expanded             button             is in the VoiceOver cursor             ,About
              expanded             button             has keyboard focus
```

#### Mismatches

##### Run #0

```diff
- Expected
+ Received

  Array [
    "About
-               expanded             button             is in the VoiceOver cursor             ",
+               collapsed             button             is in the VoiceOver cursor             ",
    "About
                expanded             button             has keyboard focus              ",
  ]
```

##### Run #1

```diff
- Expected
+ Received

  Array [
    "About
-               expanded             button             is in the VoiceOver cursor             ",
+               collapsed             button             is in the VoiceOver cursor             ",
    "About
                expanded             button             has keyboard focus              ",
  ]
```

### TestId 41

#### Comparison Set

```
About
About
              expanded             button ,About
About
              expanded             button ,About
About
              expanded             button
```

#### Mismatches

##### Run #1

```diff
- Expected
+ Received

  Array [
    "About
- About
                expanded             button ",
    "About
- About
                expanded             button ",
    "About
- About
                expanded             button ",
  ]
```

### TestId 44

#### Comparison Set

```
About
About
              collapsed             button ,About
About
              collapsed             button ,About
About
              collapsed             button
```

#### Mismatches

##### Run #1

```diff
- Expected
+ Received

  Array [
    "About
- About
                collapsed             button ",
    "About
- About
                collapsed             button ",
    "About
- About
                collapsed             button ",
  ]
```

### TestId 47

#### Comparison Set

```
 list 4 items             level 2
link
              Overview
            1 of 4
You are currently on a link. To click this link, press Control            -Option            -Space. ,Admissions
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,,
About
              collapsed             button
You are currently on a button. This item is dimmed. ,link
              Overview
            list 4 items             level 2
You are currently on a link. To click this link, press Control            -Option            -Space.
```

#### Mismatches

##### Run #1

```diff
- Expected
+ Received

  Array [
    " list 4 items             level 2
  link
                Overview
              1 of 4
  You are currently on a link. To click this link, press Control            -Option            -Space. ",
    "Admissions
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    ",
- About
-               collapsed             button
+               no action available
  You are currently on a button. This item is dimmed. ",
    "link
                Overview
              list 4 items             level 2
  You are currently on a link. To click this link, press Control            -Option            -Space. ",
  ]
```

### TestId 50

#### Comparison Set

```
 list 4 items             level 2
current page             link
              Overview
            1 of 4
You are currently on a link. To click this link, press Control            -Option            -Space. ,Admissions
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,,
About
              collapsed             button
You are currently on a button. This item is dimmed. ,current page             link
              Overview
            list 4 items             level 2
You are currently on a link. To click this link, press Control            -Option            -Space.
```

#### Mismatches

##### Run #1

```diff
- Expected
+ Received

  Array [
    " list 4 items             level 2
  current page             link
                Overview
              1 of 4
  You are currently on a link. To click this link, press Control            -Option            -Space. ",
    "Admissions
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    ",
- About
-               collapsed             button
+               no action available
  You are currently on a button. This item is dimmed. ",
    "current page             link
                Overview
              list 4 items             level 2
  You are currently on a link. To click this link, press Control            -Option            -Space. ",
  ]
```

##### Run #3

```diff
- Expected
+ Received

  Array [
-   " list 4 items             level 2
- current page             link
-               Overview
-             1 of 4
- You are currently on a link. To click this link, press Control            -Option            -Space. ",
+   "Admissions
+ Academics
+               collapsed             button             3 of 3
+ You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "Admissions
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    ",
  About
                collapsed             button
  You are currently on a button. This item is dimmed. ",
    "current page             link
                Overview
              list 4 items             level 2
  You are currently on a link. To click this link, press Control            -Option            -Space. ",
  ]
```

##### Run #4

```diff
- Expected
+ Received

  Array [
-   " list 4 items             level 2
- current page             link
-               Overview
-             1 of 4
- You are currently on a link. To click this link, press Control            -Option            -Space. ",
+   "Admissions
+ Academics
+               collapsed             button             3 of 3
+ You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "Admissions
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    ",
  About
                collapsed             button
  You are currently on a button. This item is dimmed. ",
    "current page             link
                Overview
              list 4 items             level 2
  You are currently on a link. To click this link, press Control            -Option            -Space. ",
  ]
```

### TestId 53

#### Comparison Set

```
Admissions
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,list 4 items             level 2
About
              expanded             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,Admissions
              collapsed             button             list 3 items
You are currently on a button. To click this button, press Control            -Option            -Space.
```

#### Mismatches

### TestId 56

#### Comparison Set

```
 end of list             1 of 3
link
              Campus Tours
            4 of 4
You are currently on a link. To click this link, press Control            -Option            -Space. ,Academics
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,  Navigate backwards from here
            link
You are currently on a link. To click this link, press Control            -Option            -Space.
```

#### Mismatches

##### Run #3

```diff
- Expected
+ Received

  Array [
-   " end of list             1 of 3
- link
-               Campus Tours
-             4 of 4
- You are currently on a link. To click this link, press Control            -Option            -Space. ",
+   "About
+ list 3 items
+ You are currently on a list. To move between items in this list, press Control            -Option            -Right Arrow or Control            -Option            -Left Arrow. ",
    "Academics
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "  Navigate backwards from here
              link
  You are currently on a link. To click this link, press Control            -Option            -Space. ",
  ]
```

### TestId 59

#### Comparison Set

```
end of list
Admissions
              collapsed             button             2 of 3
You are currently on a button. To click this button, press Control            -Option            -Space. ,Admissions
              collapsed             button             list 3 items
You are currently on a button. To click this button, press Control            -Option            -Space. ,Admissions
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,Admissions
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space.
```

#### Mismatches

##### Run #1

```diff
- Expected
+ Received

  Array [
    "end of list
  Admissions
                collapsed             button             2 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
-   "Admissions
-               collapsed             button             list 3 items
- You are currently on a button. To click this button, press Control            -Option            -Space. ",
+   "",
    "Admissions
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "Admissions
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
  ]
```

### TestId 62

#### Comparison Set

```
About
              collapsed             button             list 3 items
You are currently on a button. To click this button, press Control            -Option            -Space.
```

#### Mismatches

##### Run #1

```diff
- Expected
+ Received

  Array [
-   "About
-               collapsed             button             list 3 items
- You are currently on a button. To click this button, press Control            -Option            -Space. ",
+   "",
  ]
```

##### Run #3

```diff
- Expected
+ Received

  Array [
    "About
-               collapsed             button             list 3 items
+ About
+ About
+               collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
  ]
```

### TestId 65

#### Comparison Set

```
,main
            Mythical University sample page content
            region
You are currently on a region.
```

#### Mismatches

##### Run #0

```diff
- Expected
+ Received

  Array [
    "",
-   "main
-             Mythical University sample page content
-             region
- You are currently on a region. ",
+   "",
  ]
```

##### Run #1

```diff
- Expected
+ Received

  Array [
    "",
-   "main
-             Mythical University sample page content
-             region
- You are currently on a region. ",
+   "About
+               expanded             button ",
  ]
```

## VoiceOver on safari.

### Stats

- Total Rows: 75
- Unequal Rows: 14
- Percentage Unequal: 18.67%

### TestId 3

#### Comparison Set

```
Mythical University
            navigation
 list 3 items
About
              collapsed             button             1 of 3
You are currently on a button. To click this button, press Control            -Option            -Space. ,About
              collapsed             button             list 3 items
You are currently on a button. To click this button, press Control            -Option            -Space. ,About
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,About
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space.
```

#### Mismatches

##### Run #1

```diff
- Expected
+ Received

  Array [
    "Mythical University
              navigation
   list 3 items
  About
                collapsed             button             1 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
                collapsed             button             list 3 items
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
-   "About
-               collapsed             button
- You are currently on a button. To click this button, press Control            -Option            -Space. ",
+   "Form element not found",
  ]
```

##### Run #3

```diff
- Expected
+ Received

  Array [
    "Mythical University
              navigation
   list 3 items
  About
                collapsed             button             1 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
                collapsed             button             list 3 items
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
-   "About
-               collapsed             button
- You are currently on a button. To click this button, press Control            -Option            -Space. ",
+   "Form element not found",
  ]
```

##### Run #4

```diff
- Expected
+ Received

  Array [
    "Mythical University
-             navigation
   list 3 items
  About
                collapsed             button             1 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
                collapsed             button             list 3 items
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
  ]
```

### TestId 6

#### Comparison Set

```
 end of
 end of list
Academics
              collapsed             button             3 of 3
You are currently on a button. To click this button, press Control            -Option            -Space. ,Leaving Example Disclosure Navigation Menu. Entering toolbar.               show sidebar             button
Show sidebar             You are currently on a button, inside of a toolbar. To click this button, press Control            -Option            -Space. To navigate items on this toolbar, press Control            -Option, and then Up Arrow, Down Arrow, Left Arrow, or Right Arrow. To exit this toolbar, press Control            -Option            -Shift            -Up Arrow.               ,Run Test Setup
              dimmed             button
You are currently on a button. This item is dimmed. ,Run Test Setup
              dimmed             button
You are currently on a button. This item is dimmed.
```

#### Mismatches

##### Run #2

```diff
- Expected
+ Received

  Array [
    " end of
   end of list
  Academics
                collapsed             button             3 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "Leaving Example Disclosure Navigation Menu. Entering toolbar.               show sidebar             button
  Show sidebar             You are currently on a button, inside of a toolbar. To click this button, press Control            -Option            -Space. To navigate items on this toolbar, press Control            -Option, and then Up Arrow, Down Arrow, Left Arrow, or Right Arrow. To exit this toolbar, press Control            -Option            -Shift            -Up Arrow.               ",
    "Run Test Setup
                dimmed             button
  You are currently on a button. This item is dimmed. ",
-   "Run Test Setup
-               dimmed             button
- You are currently on a button. This item is dimmed. ",
+   "Form element not found",
  ]
```

### TestId 9

#### Comparison Set

```
Mythical University
 list 3 items
About
              expanded             button             1 of 3
You are currently on a button. To click this button, press Control            -Option            -Space. ,About
              expanded             button             list 3 items
You are currently on a button. To click this button, press Control            -Option            -Space. ,About
About
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,About
About
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space.
```

#### Mismatches

##### Run #1

```diff
- Expected
+ Received

  Array [
    "Mythical University
   list 3 items
  About
                expanded             button             1 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
-               expanded             button             list 3 items
+               collapsed             button             list 3 items
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
  About
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
  About
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
  ]
```

### TestId 12

#### Comparison Set

```
 end of
 end of list
Academics
              expanded             button             3 of 3
You are currently on a button. To click this button, press Control            -Option            -Space. ,Leaving Example Disclosure Navigation Menu. Entering toolbar.               show sidebar             button
Show sidebar             You are currently on a button, inside of a toolbar. To click this button, press Control            -Option            -Space. To navigate items on this toolbar, press Control            -Option, and then Up Arrow, Down Arrow, Left Arrow, or Right Arrow. To exit this toolbar, press Control            -Option            -Shift            -Up Arrow.               ,Run Test Setup
              dimmed             button
You are currently on a button. This item is dimmed. ,Run Test Setup
              dimmed             button
You are currently on a button. This item is dimmed.
```

#### Mismatches

##### Run #2

```diff
- Expected
+ Received

  Array [
    " end of
+             Mythical University
   end of list
  Academics
                expanded             button             3 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "Leaving Example Disclosure Navigation Menu. Entering toolbar.               show sidebar             button
  Show sidebar             You are currently on a button, inside of a toolbar. To click this button, press Control            -Option            -Space. To navigate items on this toolbar, press Control            -Option, and then Up Arrow, Down Arrow, Left Arrow, or Right Arrow. To exit this toolbar, press Control            -Option            -Shift            -Up Arrow.               ",
    "Run Test Setup
                dimmed             button
  You are currently on a button. This item is dimmed. ",
    "Run Test Setup
                dimmed             button
  You are currently on a button. This item is dimmed. ",
  ]
```

##### Run #3

```diff
- Expected
+ Received

  Array [
    " end of
   end of list
  Academics
                expanded             button             3 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "Leaving Example Disclosure Navigation Menu. Entering toolbar.               show sidebar             button
  Show sidebar             You are currently on a button, inside of a toolbar. To click this button, press Control            -Option            -Space. To navigate items on this toolbar, press Control            -Option, and then Up Arrow, Down Arrow, Left Arrow, or Right Arrow. To exit this toolbar, press Control            -Option            -Shift            -Up Arrow.               ",
    "Run Test Setup
                dimmed             button
  You are currently on a button. This item is dimmed. ",
-   "Run Test Setup
-               dimmed             button
- You are currently on a button. This item is dimmed. ",
+   "About
+               collapsed             button
+ You are currently on a button. To click this button, press Control            -Option            -Space. ",
  ]
```

### TestId 35

#### Comparison Set

```
About
              collapsed             button             is in the VoiceOver cursor             ,About
              collapsed             button             has keyboard focus
```

#### Mismatches

### TestId 38

#### Comparison Set

```
About
              expanded             button             is in the VoiceOver cursor             ,About
              expanded             button             has keyboard focus
```

#### Mismatches

##### Run #1

```diff
- Expected
+ Received

  Array [
    "About
-               expanded             button             is in the VoiceOver cursor             ",
+               collapsed             button             is in the VoiceOver cursor             ",
    "About
                expanded             button             has keyboard focus              ",
  ]
```

##### Run #4

```diff
- Expected
+ Received

  Array [
    "About
-               expanded             button             is in the VoiceOver cursor             ",
+               collapsed             button             is in the VoiceOver cursor             ",
    "About
                expanded             button             has keyboard focus              ",
  ]
```

### TestId 41

#### Comparison Set

```
About
About
              expanded             button ,About
About
              expanded             button ,About
About
              expanded             button
```

#### Mismatches

##### Run #0

```diff
- Expected
+ Received

  Array [
    "About
  About
                expanded             button ",
    "About
  About
                expanded             button ",
-   "About
- About
-               expanded             button ",
+   "",
  ]
```

##### Run #4

```diff
- Expected
+ Received

  Array [
    "About
  About
                expanded             button ",
    "About
  About
                expanded             button ",
-   "About
- About
-               expanded             button ",
+   "",
  ]
```

### TestId 44

#### Comparison Set

```
About
About
              collapsed             button ,About
About
              collapsed             button ,About
About
              collapsed             button
```

#### Mismatches

### TestId 47

#### Comparison Set

```
 list 4 items             level 2
link
              Overview
            1 of 4
You are currently on a link. To click this link, press Control            -Option            -Space. ,Admissions
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,,
About
              collapsed             button
You are currently on a button. This item is dimmed. ,link
              Overview
            list 4 items             level 2
You are currently on a link. To click this link, press Control            -Option            -Space.
```

#### Mismatches

### TestId 50

#### Comparison Set

```
 list 4 items             level 2
current page             link
              Overview
            1 of 4
You are currently on a link. To click this link, press Control            -Option            -Space. ,Admissions
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,,
About
              collapsed             button
You are currently on a button. This item is dimmed. ,current page             link
              Overview
            list 4 items             level 2
You are currently on a link. To click this link, press Control            -Option            -Space.
```

#### Mismatches

##### Run #1

```diff
- Expected
+ Received

  Array [
    " list 4 items             level 2
  current page             link
                Overview
              1 of 4
  You are currently on a link. To click this link, press Control            -Option            -Space. ",
    "Admissions
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
-   ",
- About
-               collapsed             button
- You are currently on a button. This item is dimmed. ",
+   "Link not found",
    "current page             link
                Overview
              list 4 items             level 2
  You are currently on a link. To click this link, press Control            -Option            -Space. ",
  ]
```

### TestId 53

#### Comparison Set

```
Admissions
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,list 4 items             level 2
About
              expanded             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,Admissions
              collapsed             button             list 3 items
You are currently on a button. To click this button, press Control            -Option            -Space.
```

#### Mismatches

### TestId 56

#### Comparison Set

```
 end of list             1 of 3
link
              Campus Tours
            4 of 4
You are currently on a link. To click this link, press Control            -Option            -Space. ,Academics
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,  Navigate backwards from here
            link
You are currently on a link. To click this link, press Control            -Option            -Space.
```

#### Mismatches

##### Run #3

```diff
- Expected
+ Received

  Array [
-   " end of list             1 of 3
- link
-               Campus Tours
-             4 of 4
- You are currently on a link. To click this link, press Control            -Option            -Space. ",
+   "About
+ list 3 items
+ You are currently on a list. To move between items in this list, press Control            -Option            -Right Arrow or Control            -Option            -Left Arrow. ",
    "Academics
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "  Navigate backwards from here
              link
  You are currently on a link. To click this link, press Control            -Option            -Space. ",
  ]
```

### TestId 59

#### Comparison Set

```
end of list
Admissions
              collapsed             button             2 of 3
You are currently on a button. To click this button, press Control            -Option            -Space. ,Admissions
              collapsed             button             list 3 items
You are currently on a button. To click this button, press Control            -Option            -Space. ,Admissions
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,Admissions
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space.
```

#### Mismatches

### TestId 62

#### Comparison Set

```
About
              collapsed             button             list 3 items
You are currently on a button. To click this button, press Control            -Option            -Space.
```

#### Mismatches

### TestId 65

#### Comparison Set

```
,main
            Mythical University sample page content
            region
You are currently on a region.
```

#### Mismatches

##### Run #4

```diff
- Expected
+ Received

  Array [
    "",
-   "main
-             Mythical University sample page content
-             region
- You are currently on a region. ",
+   "About
+ About
+               expanded             button ",
  ]
```

## VoiceOver on firefox.

### Stats

- Total Rows: 75
- Unequal Rows: 22
- Percentage Unequal: 29.33%

### TestId 3

#### Comparison Set

```
Mythical University
            navigation
 list 3 items
About
              collapsed             button             1 of 3
You are currently on a button. To click this button, press Control            -Option            -Space. ,About
              collapsed             button             list 3 items
You are currently on a button. To click this button, press Control            -Option            -Space. ,About
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,About
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space.
```

#### Mismatches

##### Run #2

```diff
- Expected
+ Received

  Array [
    "Mythical University
-             navigation
   list 3 items
  About
                collapsed             button             1 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
                collapsed             button             list 3 items
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
  ]
```

### TestId 6

#### Comparison Set

```
 end of
 end of list
Academics
              collapsed             button             3 of 3
You are currently on a button. To click this button, press Control            -Option            -Space. ,Leaving Example Disclosure Navigation Menu. Entering toolbar.               show sidebar             button
Show sidebar             You are currently on a button, inside of a toolbar. To click this button, press Control            -Option            -Space. To navigate items on this toolbar, press Control            -Option, and then Up Arrow, Down Arrow, Left Arrow, or Right Arrow. To exit this toolbar, press Control            -Option            -Shift            -Up Arrow.               ,Run Test Setup
              dimmed             button
You are currently on a button. This item is dimmed. ,Run Test Setup
              dimmed             button
You are currently on a button. This item is dimmed.
```

#### Mismatches

##### Run #0

```diff
- Expected
+ Received

  Array [
    " end of
+             Mythical University
   end of list
  Academics
                collapsed             button             3 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "Leaving Example Disclosure Navigation Menu. Entering toolbar.               show sidebar             button
  Show sidebar             You are currently on a button, inside of a toolbar. To click this button, press Control            -Option            -Space. To navigate items on this toolbar, press Control            -Option, and then Up Arrow, Down Arrow, Left Arrow, or Right Arrow. To exit this toolbar, press Control            -Option            -Shift            -Up Arrow.               ",
    "Run Test Setup
                dimmed             button
  You are currently on a button. This item is dimmed. ",
    "Run Test Setup
                dimmed             button
  You are currently on a button. This item is dimmed. ",
  ]
```

##### Run #2

```diff
- Expected
+ Received

  Array [
    " end of
   end of list
  Academics
                collapsed             button             3 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "Leaving Example Disclosure Navigation Menu. Entering toolbar.               show sidebar             button
  Show sidebar             You are currently on a button, inside of a toolbar. To click this button, press Control            -Option            -Space. To navigate items on this toolbar, press Control            -Option, and then Up Arrow, Down Arrow, Left Arrow, or Right Arrow. To exit this toolbar, press Control            -Option            -Shift            -Up Arrow.               ",
-   "Run Test Setup
-               dimmed             button
- You are currently on a button. This item is dimmed. ",
+   "Button not found",
    "Run Test Setup
                dimmed             button
  You are currently on a button. This item is dimmed. ",
  ]
```

##### Run #4

```diff
- Expected
+ Received

  Array [
    " end of
   end of list
  Academics
                collapsed             button             3 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
-   "Leaving Example Disclosure Navigation Menu. Entering toolbar.               show sidebar             button
- Show sidebar             You are currently on a button, inside of a toolbar. To click this button, press Control            -Option            -Space. To navigate items on this toolbar, press Control            -Option, and then Up Arrow, Down Arrow, Left Arrow, or Right Arrow. To exit this toolbar, press Control            -Option            -Shift            -Up Arrow.               ",
+   "",
    "Run Test Setup
                dimmed             button
  You are currently on a button. This item is dimmed. ",
    "Run Test Setup
                dimmed             button
  You are currently on a button. This item is dimmed. ",
  ]
```

### TestId 9

#### Comparison Set

```
Mythical University
 list 3 items
About
              expanded             button             1 of 3
You are currently on a button. To click this button, press Control            -Option            -Space. ,About
              expanded             button             list 3 items
You are currently on a button. To click this button, press Control            -Option            -Space. ,About
About
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,About
About
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space.
```

#### Mismatches

##### Run #0

```diff
- Expected
+ Received

  Array [
    "Mythical University
   list 3 items
  About
                expanded             button             1 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
                expanded             button             list 3 items
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "About
  About
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
-   "About
- About
-               collapsed             button
- You are currently on a button. To click this button, press Control            -Option            -Space. ",
+   "Button not found",
  ]
```

### TestId 12

#### Comparison Set

```
 end of
 end of list
Academics
              expanded             button             3 of 3
You are currently on a button. To click this button, press Control            -Option            -Space. ,Leaving Example Disclosure Navigation Menu. Entering toolbar.               show sidebar             button
Show sidebar             You are currently on a button, inside of a toolbar. To click this button, press Control            -Option            -Space. To navigate items on this toolbar, press Control            -Option, and then Up Arrow, Down Arrow, Left Arrow, or Right Arrow. To exit this toolbar, press Control            -Option            -Shift            -Up Arrow.               ,Run Test Setup
              dimmed             button
You are currently on a button. This item is dimmed. ,Run Test Setup
              dimmed             button
You are currently on a button. This item is dimmed.
```

#### Mismatches

##### Run #2

```diff
- Expected
+ Received

  Array [
    " end of
+             Mythical University
   end of list
  Academics
                expanded             button             3 of 3
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "Leaving Example Disclosure Navigation Menu. Entering toolbar.               show sidebar             button
  Show sidebar             You are currently on a button, inside of a toolbar. To click this button, press Control            -Option            -Space. To navigate items on this toolbar, press Control            -Option, and then Up Arrow, Down Arrow, Left Arrow, or Right Arrow. To exit this toolbar, press Control            -Option            -Shift            -Up Arrow.               ",
    "Run Test Setup
                dimmed             button
  You are currently on a button. This item is dimmed. ",
-   "Run Test Setup
-               dimmed             button
- You are currently on a button. This item is dimmed. ",
+   "About
+               collapsed             button
+ You are currently on a button. To click this button, press Control            -Option            -Space. ",
  ]
```

### TestId 35

#### Comparison Set

```
About
              collapsed             button             is in the VoiceOver cursor             ,About
              collapsed             button             has keyboard focus
```

#### Mismatches

### TestId 38

#### Comparison Set

```
About
              expanded             button             is in the VoiceOver cursor             ,About
              expanded             button             has keyboard focus
```

#### Mismatches

##### Run #3

```diff
- Expected
+ Received

  Array [
    "About
-               expanded             button             is in the VoiceOver cursor             ",
+               collapsed             button             is in the VoiceOver cursor             ",
    "About
                expanded             button             has keyboard focus              ",
  ]
```

### TestId 41

#### Comparison Set

```
About
About
              expanded             button ,About
About
              expanded             button ,About
About
              expanded             button
```

#### Mismatches

##### Run #1

```diff
- Expected
+ Received

  Array [
    "About
  About
                expanded             button ",
    "About
  About
                expanded             button ",
-   "About
- About
-               expanded             button ",
+   "",
  ]
```

##### Run #2

```diff
- Expected
+ Received

  Array [
    "About
- About
                expanded             button ",
    "About
- About
                expanded             button ",
    "About
- About
                expanded             button ",
  ]
```

### TestId 44

#### Comparison Set

```
About
About
              collapsed             button ,About
About
              collapsed             button ,About
About
              collapsed             button
```

#### Mismatches

##### Run #0

```diff
- Expected
+ Received

  Array [
    "About
  About
                collapsed             button ",
    "About
  About
                collapsed             button ",
    "About
- About
                collapsed             button ",
  ]
```

##### Run #1

```diff
- Expected
+ Received

  Array [
    "About
  About
                collapsed             button ",
-   "About
- About
-               collapsed             button ",
+   "",
    "About
  About
                collapsed             button ",
  ]
```

##### Run #2

```diff
- Expected
+ Received

  Array [
    "About
- About
                collapsed             button ",
    "About
- About
                collapsed             button ",
    "About
- About
                collapsed             button ",
  ]
```

### TestId 47

#### Comparison Set

```
 list 4 items             level 2
link
              Overview
            1 of 4
You are currently on a link. To click this link, press Control            -Option            -Space. ,Admissions
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,,
About
              collapsed             button
You are currently on a button. This item is dimmed. ,link
              Overview
            list 4 items             level 2
You are currently on a link. To click this link, press Control            -Option            -Space.
```

#### Mismatches

##### Run #2

```diff
- Expected
+ Received

  Array [
    " list 4 items             level 2
  link
                Overview
              1 of 4
  You are currently on a link. To click this link, press Control            -Option            -Space. ",
    "Admissions
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    ",
- About
-               collapsed             button
+               no action available
  You are currently on a button. This item is dimmed. ",
    "link
                Overview
              list 4 items             level 2
  You are currently on a link. To click this link, press Control            -Option            -Space. ",
  ]
```

### TestId 50

#### Comparison Set

```
 list 4 items             level 2
current page             link
              Overview
            1 of 4
You are currently on a link. To click this link, press Control            -Option            -Space. ,Admissions
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,,
About
              collapsed             button
You are currently on a button. This item is dimmed. ,current page             link
              Overview
            list 4 items             level 2
You are currently on a link. To click this link, press Control            -Option            -Space.
```

#### Mismatches

##### Run #2

```diff
- Expected
+ Received

  Array [
    " list 4 items             level 2
  current page             link
                Overview
              1 of 4
  You are currently on a link. To click this link, press Control            -Option            -Space. ",
    "Admissions
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    ",
- About
-               collapsed             button
+               no action available
  You are currently on a button. This item is dimmed. ",
    "current page             link
                Overview
              list 4 items             level 2
  You are currently on a link. To click this link, press Control            -Option            -Space. ",
  ]
```

### TestId 53

#### Comparison Set

```
Admissions
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,list 4 items             level 2
About
              expanded             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,Admissions
              collapsed             button             list 3 items
You are currently on a button. To click this button, press Control            -Option            -Space.
```

#### Mismatches

##### Run #2

```diff
- Expected
+ Received

  Array [
-   "Admissions
+   "About
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "list 4 items             level 2
  About
                expanded             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "Admissions
                collapsed             button             list 3 items
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
  ]
```

### TestId 56

#### Comparison Set

```
 end of list             1 of 3
link
              Campus Tours
            4 of 4
You are currently on a link. To click this link, press Control            -Option            -Space. ,Academics
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,  Navigate backwards from here
            link
You are currently on a link. To click this link, press Control            -Option            -Space.
```

#### Mismatches

##### Run #1

```diff
- Expected
+ Received

  Array [
-   " end of list             1 of 3
- link
-               Campus Tours
-             4 of 4
- You are currently on a link. To click this link, press Control            -Option            -Space. ",
+   "About
+               collapsed             button             1 of 3
+ list 3 items
+ You are currently on a list. To move between items in this list, press Control            -Option            -Right Arrow or Control            -Option            -Left Arrow. ",
    "Academics
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "  Navigate backwards from here
              link
  You are currently on a link. To click this link, press Control            -Option            -Space. ",
  ]
```

##### Run #2

```diff
- Expected
+ Received

  Array [
-   " end of list             1 of 3
- link
-               Campus Tours
-             4 of 4
- You are currently on a link. To click this link, press Control            -Option            -Space. ",
+   "About
+ list 3 items
+ You are currently on a list. To move between items in this list, press Control            -Option            -Right Arrow or Control            -Option            -Left Arrow. ",
    "Academics
                collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
    "  Navigate backwards from here
              link
  You are currently on a link. To click this link, press Control            -Option            -Space. ",
  ]
```

### TestId 59

#### Comparison Set

```
end of list
Admissions
              collapsed             button             2 of 3
You are currently on a button. To click this button, press Control            -Option            -Space. ,Admissions
              collapsed             button             list 3 items
You are currently on a button. To click this button, press Control            -Option            -Space. ,Admissions
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space. ,Admissions
              collapsed             button
You are currently on a button. To click this button, press Control            -Option            -Space.
```

#### Mismatches

### TestId 62

#### Comparison Set

```
About
              collapsed             button             list 3 items
You are currently on a button. To click this button, press Control            -Option            -Space.
```

#### Mismatches

##### Run #0

```diff
- Expected
+ Received

  Array [
    "About
-               collapsed             button             list 3 items
+ About
+ About
+               collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
  ]
```

##### Run #1

```diff
- Expected
+ Received

  Array [
    "About
-               collapsed             button             list 3 items
+ About
+ About
+               collapsed             button
  You are currently on a button. To click this button, press Control            -Option            -Space. ",
  ]
```

### TestId 65

#### Comparison Set

```
,About
About
              expanded             button
```

#### Mismatches

##### Run #1

```diff
- Expected
+ Received

  Array [
    "",
-   "About
- About
-               expanded             button ",
+   "Mythical University sample page content
+             region
+ You are currently on a region. ",
  ]
```

##### Run #2

```diff
- Expected
+ Received

  Array [
    "",
-   "About
- About
-               expanded             button ",
+   "main
+             Mythical University sample page content
+             region
+ You are currently on a region. ",
  ]
```

##### Run #4

```diff
- Expected
+ Received

  Array [
    "",
-   "About
- About
-               expanded             button ",
+   "main
+             Mythical University sample page content
+             region
+ You are currently on a region. ",
  ]
```
