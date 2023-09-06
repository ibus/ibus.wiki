We need to compile preedit implementations by IBus engines before we think preedit colors in Wayland.

# Current engine's preedit color

ibus-anthy
|Name|Attribute|Image|Description|
|:---|:---|:---|:---|
|WholePreedit|IBUS_ATTR_UNDERLINE_SINGLE|![WholePreedit for ibus-anthy](http://ibus.github.io/images/anthy-preedit-whole.png)|Whole the preedit has a single underline.|
|ActiveSegment|BG(200, 200, 240)|![ActiveSegment for ibus-anthy](http://ibus.github.io/images/anthy-preedit-active.png)|Active segment's background is drawn a purple color.|
|ActiveSegment|FG(0, 0, 0)|![ActiveSegment for ibus-anthy](http://ibus.github.io/images/anthy-preedit-active.png)|Active segment's string is drawn a black color.|

ibus-typing-booster
|Name|Attribute|Image|Description|
|:---|:---|:---|:---|
|Typed part of preedit|underline single/double/low/none (Default is underline single)|![Normal preedit](https://mfabian.fedorapeople.org/misc/Wayland-Preedit-Colors/ibus-typing-booster-normal-preedit.png)|The part of the preedit the user has actually typed. Default is underline. But no underline can be useful to emulate the default style of ibus-m17n and also to make the preedit less distracting if Typing Booster is configured to show candidates only on request|
|Inline completion|No underline, different colour, default is gray: FG(127,127,127)|![Inline completion](https://mfabian.fedorapeople.org/misc/Wayland-Preedit-Colors/ibus-typing-booster-inline-completion.png)|The part of the preedit already typed by the user looks “normal”, the suggested completion has no underline and a different color (Medium gray by default because this works on light and dark backgrounds but it is user configurable). [Video showing inline completion](https://mike-fabian.github.io/ibus-typing-booster/videos/user-docs/inline-completion.webm)|
|Spellchecking error|Different color, default is red FG(164,0,0)|![Spellchecking error](https://mfabian.fedorapeople.org/misc/Wayland-Preedit-Colors/ibus-typing-booster-spellchecking-failure.png)|When the preedit fails spellchecking, it is displayed in a different color. [Video showing spellchecking the preedit](https://mike-fabian.github.io/ibus-typing-booster/videos/user-docs/spellchecking-preedit-and-candidate-list.webm)|
|Incomplete compose sequence|Optionally different color, default optional color is gray FG(127,127,127)|![Incomplete compose sequence](https://mfabian.fedorapeople.org/misc/Wayland-Preedit-Colors/ibus-typing-booster-compose-part-of-preedit.png)|When typing a compose sequence inside the preedit, it can be confusing if it looks exactly like the rest of the preedit, especially because the leading Multi_key · is hidden when the next key is typed. I.e. when inserting a “œ” into “sur” to make it “sœur”, after typing `Multi_key` `o` the preedit shows “sour” and if the “o” looks exactly like the rest of the preedit it is confusing. [Video showing color for incomplete compose sequences](https://mike-fabian.github.io/ibus-typing-booster/videos/user-docs/optional-color-for-the-compose-preedit.webm)|

ibus-table
|Name|Attribute|Image|Description|
|:---|:---|:---|:---|
|Preedit with “pre-committed” parts|The “pre-committed” parts have different color: Left FG(#F90F0F), Right FG(#1EDC1A)|![Preedit with 3 parts, two of them pre-committed, oneone still in edit](https://mfabian.fedorapeople.org/misc/Wayland-Preedit-Colors/ibus-table-preedit-with-committed-parts.png)|This shows a preedit where the left character (red) has been already pre-committed (but not fully committed, it is still in preedit), the right character (green) as well. The cursor has been moved back into the middle and a character has been inserted which is still in edit (the candidate has not been finalized). This is a feature used by some Chinese input methods like Wubi to write a (possibly very long) string into the preedit and get a new key sequence defined in the end to type that string easily in future. To do this, it is sometimes necessary to write a Chinese character and “pre-commit” it and then add more Chinese characters to the preedit and only really commit the preedit when all is finished.|
|Preedit with invalid input part|The “invalid” part has a different color: FG(#FF00FF)|![Preedit with invalid part](https://mfabian.fedorapeople.org/misc/Wayland-Preedit-Colors/ibus-table-preedit-with-invalid-part.png)|For some Chinese input methods, e.g. [Cangjie](https://en.wikipedia.org/wiki/Cangjie_input_method) there are key sequences which are valid and others which are not because they do not produce any Chinese character. The key(s) typed which made the sequence invalid are shown in a different color (here purple). That helps when learning the correct sequences.|

ibus-m17n
|Name|Attribute|Image|Description|
|:---|:---|:---|:---|
|Normal input| No styling by default, optionally underline and/or foreground and background colors|![Hindi itrans with underline preedit](https://mfabian.fedorapeople.org/misc/Wayland-Preedit-Colors/ibus-m17n-underline.png)|ibus-m17n only does very simple, straightforward transliterations. Therefore, it is usually not necessary to style the preedit in any way at all. Movements in the preedit with the arrow keys are not possible, the only way a not committed preedit can still be changed is with BackSpace. As one can do no special things at all in the preedit, any kind of styling is kind of useless. I think even an underline is already “too much”, it doesn’t help with anything it is just a bit distracting. As ibus-m17n input methods are so simple transliterations, they feel basically like keyboard layouts, no styling necessary. Nevertheless ibus-m17n does have options to use different types of underlines and/or foreground and background colours for the preedit. A few users might like that, but I guess most use the default with no styling at all which is probably best for ibus-m17n. Line 2 in the screenshot shows typing “Namaste” with m17n:hi:itrans with the optional underline. Line 1 in the screenshot shows how it would look by default (on Xorg, Wayland currently forces the underline). The underline is not helpful here.|

ibus-hangul
|Name|Attribute|Image|Description|
|:---|:---|:---|:---|
|InternalPreeditString|IBUS_ATTR_UNDERLINE_SINGLE|No image|The internal preedit string has a single underline.|
|ComposingSyllable|FG(255, 255, 255)|![ComposingSyllable for ibus-hangul](https://pwu.fedorapeople.org/screenshots/ibus_color/ibus-hangul-composing.png)|Composing syllable's foreground is drawn a white color.|
|ComposingSyllable|BG(0, 0, 0)|![ComposingSyllable for ibus-hangul](https://pwu.fedorapeople.org/screenshots/ibus_color/ibus-hangul-composing.png)|Composing syllable's background is drawn a black color.|

ibus-libpinyin
|Name|Attribute|Image|Description|
|:---|:---|:---|:---|
|Normal Preedit|IBUS_ATTR_UNDERLINE_SINGLE|![Normal preedit](https://pwu.fedorapeople.org/screenshots/ibus_color/ibus-libpinyin-preedit.png)|The normal preedit string has a single underline.|


## Proposal semantic enum values for IBus preedit colors in Wayland
|Key|Attribute|IBus RGB color|Description|
|:---|:---|:---|:---|
|IBUS_ATTR_PREEDIT_NONE|no underlines and normal colors|N/A|A preedit string has no underlines and does not change colors. (M17N and Typing-booster)|
|IBUS_ATTR_PREEDIT_WHOLE|single underline|#000000|Most language engines wish to draw underline in the typed whole preedit string except for the prediction string. (Chinese, Japanese, Typing-booster)|
|IBUS_ATTR_PREEDIT_SELECTION|foreground color and background color|FG#000000, BG#C8C8F0|Modifying an active segment is distinguished against whole the preedit text. (Hangul, Japanese)|
|IBUS_ATTR_PREEDIT_PREDICTION|foreground color|#7F7F7F|A prediction string can be appended after the typed string. (Typing-booster)|
|IBUS_ATTR_PREEDIT_PREFIX|foreground color|#F90F0F|A prefix string can be an informative color. (Table)|
|IBUS_ATTR_PREEDIT_SUFFIX|foreground color|#1EDC1A|A suffix string can be an informative color. (Table)|
|IBUS_ATTR_PREEDIT_ERROR_SPELLING|foreground color|#A40000|An detected typo could be an error color with a spelling check or the word could not be found in a dictionary. The underline color also might be more visible.  (Typing-booster, Table)|
|IBUS_ATTR_PREEDIT_ERROR_COMPOSE|foreground color|#FF00FF|A wrong compose key could be an error color. (Typing-booster)|


# Current engine's candidate color on the candidate popup window
Common engine color
|Name|Attribute|Image|Description|
|:---|:---|:---|:---|
|ActiveCandidate|ibus_lookup_table_get_cursor_in_page()|![Active candiate for ibus-anthy](http://ibus.github.io/images/common-lookup-active.png)|Active candidate is drawn with a selected text color of GTK's widget color.|

ibus-libpinyin
|Name|Attribute|Image|Description|
|:---|:---|:---|:---|
|User Candidate|FG(0, 0, 239)|![User candidate](https://pwu.fedorapeople.org/screenshots/ibus_color/ibus-libpinyin-candidates.png) ![Enlarged User candidate](https://pwu.fedorapeople.org/screenshots/ibus_color/ibus-libpinyin-candidates2.png)|The user candidate is from user dictionary, and can be deleted from the dictionary. The third and fourth candidates are user candidates. The user candidate's foreground is drawn a blue color.|
|Punctuation Candidate|FG(0, 68, 102)|No image (TBD)|The punctuation candidate is used when input the punctuation character. The punctuation candidate's foreground is drawn a dark blue color.|

ibus-typing-booster

ibus-typing-booster does not use colors in the candidate list by default, but optionally one can choose different colors for 3 types of candidates. It can be very useful to use these colors to see for what reason certain candidates show up. In the examples shown below, it helps to see whether a word has been typed before, whether an accent insensitive completion of the typed word appears to be in the French or English dictionaries, or whether hunspell would offer a spellchecking correction for the typed word.

|Name|Attribute|Image|Description|
|:---|:---|:---|:---|
|User candidate| black |![Normal preedit](https://mfabian.fedorapeople.org/misc/Wayland-Colors/ibus-typing-booster-colors-in-candidate-list.png)|A candidate which has been typed by the user before is black, two candidates from the dictionaries are gray, 3 spell checking candidates are red.|
|Dictionary candidate| gray |![Normal preedit](https://mfabian.fedorapeople.org/misc/Wayland-Colors/ibus-typing-booster-colors-in-candidate-list-dictionary.png)|A candidate which has been typed before is black, 5 candidates form the French dictionary are gray.|
|Spellchecking candidate| red |![Normal preedit](https://mfabian.fedorapeople.org/misc/Wayland-Colors/ibus-typing-booster-colors-in-candidate-list-spellcheck.png)|Candidates suggesting a different spelling are red.|


## Proposal semantic enum values for IBus lookup table colors in Wayland without ActiveCandidate color
|Key|Attribute|IBus RGB color|Description|
|:---|:---|:---|:---|
|IBUS_ATTR_LOOKUP_NONE|no underlines and normal colors|N/A|normal candidates have no underlines and does not change colors. (All)|
|IBUS_ATTR_LOOKUP_SELECTION|foreground color|System color|Selected candidate. The system color is pulled from GTK_STATE_FLAG_SELECTED flag in GTK lookup table. (All)|
|IBUS_ATTR_LOOKUP_USER_DICT|foreground color|#0000EF|User typed the candidate previously or the candidate is pulled from a user dict. (Chinese, Typing-booster)|
|IBUS_ATTR_LOOKUP_SYSTEM_ALTERNATE|foreground color|Gray|The candidates are pulled from an alternate dictionary likes another language one. (Chinese, Typing-booster)|
|IBUS_ATTR_LOOKUP_SUGGESTION|foreground color|Red|The candidates do not match with the user preedit string but they are proposed with new spelling checks. (Typing-booster)|
