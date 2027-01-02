# Spreadsheets

A spreadsheet contains tables that the developers wrote in an office program, such as the texts of the game and the prices in the shop.
It is the data of a record in the table of spreadsheets of an [EDB](12-edb.md). The record has a field `kind` that selects the layout.

| Subpage | Subject |
|---|---|
| [Value sheets](71-value-sheets.md) | The columns of each spreadsheet of kind 2 |
| [Texts](72-text.md) | The lists of texts that a spreadsheet of kind 1 points to |
| [Fonts](73-fonts.md) | The characters for drawing the texts |

## Layout

### Kind 1: texts (4 + 8 × count bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | count | |
| 0x04 | Part[count] | parts | |

### Part (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | section | Hashcode of a [section](12-edb.md#sections), with a different language number. Not used. See Rules. |
| 0x04 | u32 | reference | Index in the table of references. The data of the reference is a [list of texts](72-text.md). |

### Kind 2: values

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | count | Number of tables |
| 0x04 | s32[count] | offsets | Relative offset of each table |
| | Table[count] | tables | Without space between them |

### Table

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | row_count | 0 in some files |
| 0x04 | Row[row_count] | rows | |

## Rules

- The size and the columns of a row are not in the file. The code knows them. See [Value sheets](71-value-sheets.md).
- After the last table, zeros fill the data up to a multiple of 16, or up to the next data.
- The language number of `section` in a part is the real number divided by 2, with bit 0 set to 1. So French (5) and German (7) both have 3.
  Use the section of the reference to find the language.

## Example

`gameinfo.edb`, spreadsheet 14000027. Offsets are from the start of the spreadsheet.

```
00  02 00 00 00     count           2
04  08 00 00 00     offsets[0]      0x04 + 0x08 = 0x0C
08  58 06 00 00     offsets[1]      0x08 + 0x658 = 0x660
0C  65 00 00 00     row_count       101 rows of 16 bytes
10  69 00 00 44     first row: objective 44000069
14  0A 02 00 28     text 2800020A
18  11 02 00 28     title 28000211
1C  01 00 00 00     character 1 (Spyro)
```
