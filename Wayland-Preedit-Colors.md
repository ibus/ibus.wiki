We need to compile preedit implementations by IBus engines before we think preedit colors in Wayland.

# Current engine's preedit color

ibus-anthy
|Name|Attribute|Image|Description|
|:---|:---|:---|:---|
|WholePreedit|IBUS_ATTR_UNDERLINE_SINGLE||Whole the preedit has a single underline.|
|ActiveSegment|BG(200, 200, 240)||Active segment's background is drawn a purple color.|
|ActiveSegment|FG(0, 0, 0)||Active segment's string is drawn a black color.|

ibus-hangul

ibus-libpinyin

ibus-table

ibus-typing-booster
