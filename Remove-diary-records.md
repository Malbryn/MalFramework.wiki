## Description
If you want to keep the diary section clean, you can remove some of the diary sections with these codes.

## File
`mission_framework\core\credits\functions\fnc_addCredits.sqf`

## Code
```sqf
// CBA
[{!isNil "cba_help_DiaryRecordAddons"}, {
    player removeDiarySubject "cba_help_docs";
}] call CFUNC(waitUntilAndExecute);

// SFP
[{player diarySubjectExists "SFP"}, {
    player removeDiarySubject "SFP";
}] call CFUNC(waitUntilAndExecute);

```