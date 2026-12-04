# Errors

A caller reacts to a failed read or write by its cause. Each cause is a sentinel error, and some causes also have an error type with fields. Match the sentinel with `errors.Is`, and read the fields with `errors.As`. Both work through any number of `%w` wraps.

Example: block 1 of a SubRip file has `00:00:05,000 => 00:00:07,000` on line 6, where the timing line must be. `stbox.Parse` returns a `*ParseError` with `Format` `srt` and `Line` 6.

<!-- example: ExampleParse_error -->
```go
content := "1\n00:00:01,000 --> 00:00:04,000\nHello\n\n2\n00:00:05,000 => 00:00:07,000\nWorld\n"

r := strings.NewReader(content)
_, _, err := stbox.Parse(r, r.Size(), stbox.ReadOptions{Format: stbox.SubRip})
if perr, ok := errors.AsType[*stbox.ParseError](err); ok {
	fmt.Println(perr.Format, perr.Line)
}
fmt.Println(errors.Is(err, stbox.ErrParse))
fmt.Println(err)
// Output:
// srt 6
// true
// srt: line 6: block #1 has no timing line on its second line. The line is "00:00:05,000 => 00:00:07,000"
```

## Causes

| Go | Returned for |
|:--- |:--- |
| `ErrParse`, `*ParseError` | content that a reader cannot read. A byte that is not valid in the source encoding, in both modes. Invalid UTF-8 in strict mode, for the formats of [Invalid UTF-8](encodings.md#invalid-utf-8). A library JSON document with a wrong shape |
| `ErrUnsupportedFormat` | a read of a format without a reader, such as `txt`. A write of a format without a writer. A `Format` value that no registry row lists, such as `Format("foo")`. A read of a video file with a `Format` set, which says to read it by track. A read of a video file with no subtitle track or with 2 or more, as a `*TrackError`. `Tracks` on content that is no video file |
| `ErrNoFormatDetected` | detection found no format, see [detection.md](detection.md). Also matches `ErrUnsupportedFormat` |
| `ErrInvalidArgument`, `*InvalidArgumentError` | an invalid option or argument, for example frame rate 0 or NaN. An unknown `ReadOptions.Encoding`. A negative `ReadOptions.Track` or `size`. A `Track` on a subtitle file, or a `Track` that no track of the video file has. A retime or `Append` that moves a cue time to 100000 h or more, for example `Scale(1e300)`. MicroDVD output without a frame rate. CSV output with frame times and no frame rate. Format data that fails its type check in a setter |
| `ErrCueNotFound` | `RemoveCue`, `SplitCue` and `JoinCues` with an index that has no cue |
| `ErrUnwritable`, `*UnwritableError` | the output format cannot hold the subtitle. Text that is not valid UTF-8 in a JSON format, TTML or SAMI output, which also matches `ErrInvalidUTF8`. An image cue without lines in a text format, such as `cue #3 holds an image but no text, and srt needs text`. A stored TTML head that is not valid XML. An `ass.WriteOptions.Style` that the `Format:` line of the stored styles lacks |
| `ErrInvalidUTF8` | text that an output format cannot hold because it is not valid UTF-8. It is the `Err` of the `*UnwritableError`. Read the input again with its source encoding | none, part of `UnwritableContentException` 108 |
| the `*fs.PathError` of package `os`, wrapped | a file that does not exist or cannot be read or written. Test it with `errors.Is(err, fs.ErrNotExist)` |

- **No codes**: the library has no numeric error codes. `errors.Is` and `errors.As` replace them.
- **No catch-all**: no sentinel matches every library error. A caller matches the causes it handles, so errors of its own reader, such as a closed network stream, stay apart.
- **No panics**: bad input and bad options return one of the errors above. A panic is a library bug.
- **Which cause**: the sentinels and the types are API. A minor release may change which one a given cause returns, see [compatibility.md](compatibility.md#changes-a-minor-release-can-make).
- **Wraps**: `ErrUnsupportedFormat` and `ErrCueNotFound` arrive wrapped with details, for example `stbox: cue not found: index 4, the subtitle has 2 cues`.

## Error types

All 4 types live in package `model`. Package `stbox` aliases them under the same names.

| Type | Fields | `Error()` |
|:--- |:--- |:--- |
| `*ParseError` | `Format`, `Line`, `Msg`, `Option`, `Err` | `srt: line 6: Msg`. No `line N: ` when `Line` is 0. `stbox` in place of the format when `Format` is "" |
| `*UnwritableError` | `Format`, `CueIndex`, `Reason`, `Err` | `sami: Reason` |
| `*TrackError` | `Container`, `Tracks` | `stbox: unsupported format: the MKV or WebM file has 6 subtitle tracks`. Matches `ErrUnsupportedFormat`, not `ErrNoFormatDetected`. `Tracks` is empty when the file has no subtitle track |
| `*InvalidArgumentError` | `Option`, `Msg` | `stbox: invalid argument: WriteOptions.MicroDVD.FrameRate: Msg`. No option part when `Option` is "" |

- **Cause**: `Unwrap` of `*ParseError` and `*UnwritableError` returns `Err`, for example an error of the standard library. `Error()` shows `Err` only when the message field is empty, because the message quotes the cause where it matters.
- **Message text**: `Msg` and `Reason` follow Go style, as `staticcheck` ST1005 checks. The first letter is lower case, unless the message starts with a Go identifier such as `ReadOptions.Track`, a quoted value or a name written in capitals such as `SCC`, `MKV` or `UTF-8`. The message has no final `.`, `!` or `:`. Sentences inside a message stay as they are, with `. ` between them. Example: `the frame rate is unknown. Pass ReadOptions.MicroDVD.FrameRate` becomes `the frame rate is unknown. Pass ReadOptions.MicroDVD.FrameRate`. `ParseWarning.Message` stays a full sentence. The CLI writes its own messages as full sentences.
- **No identifiers in messages**: a message never names a Go identifier or a CLI flag. A missing or bad option goes in `Option` as its Go path, such as `ReadOptions.MicroDVD.FrameRate`. A sentinel in `Err` names an edit that the caller must make first.
- **Cue index**: `UnwritableError.CueIndex` is the 0-based index of the first cue that the format cannot hold. It is -1 when no single cue causes the error.

## Line numbers

`ParseError.Line` is the 1-based input line. 0 means that the reader does not know it.

| Reader | Line |
|:--- |:--- |
| SubRip, WebVTT | the line of the error. A message about a missing cue number or timing line quotes the line, cut to 60 characters with `...` |
| TTML | the line of the element, the line of the `>` that ends its start tag. The first line of the skipped text for text before the XML. 0 for a time expression that is not valid or that alone reaches 100000 hours, for a file that is not well-formed XML and for a root that is not `<tt>` |
| DCP subtitles | the line of the `<Subtitle>` element for a time or image error, as for TTML. The first line of the skipped text for text before the XML. 0 for XML that is not well-formed and for a wrong root |
| SBV | the line of the error, which is the timing line. A message about a missing timing line quotes the line, cut to 60 characters with `...` |
| library JSON | 0 |
| ASS and SSA | the line of the error: the event line, or the `Format:` line for a field name that is a number. A file without `[Events]` and `[Script Info]` gives 0 |
| MicroDVD | the line of the error. A missing or bad frame rate gives 0 |
| SAMI | the line of the `<SYNC` tag. `the SAMI file has no class X` has no line |
| MPL2, TMPlayer | the line of the error |
| MPSub | the line of the error. A cue without text reports its timing line |
| LRC | 0. `the file has text but no cues` gives the first line of plain text |
| CSV and TSV | the line where the row starts, also for an unclosed quote. A missing column gives the line of the header row, or 1 without a header row |
| SubViewer | the line of the error: the header line, the timing line or the time line |
| Spruce STL | the line of the error |
| QuickTime text | the line of the error. A missing `{QTtext}` reports line 1, and a swapped cue reports the line of its timestamp |
| SCC | the line of the error: the header line, the code line or the line with the bad byte pair. A file with no header gives the first non-empty line |
| EBU STL | 0. A binary format has no lines |
| Cavena 890 | 0. A binary format has no lines |
| PAC | 0. A binary format has no lines |
| PGS | 0. A binary format has no lines |

Each format adds its row here when its reader ships.

[Lenient mode](lenient-parsing.md) turns a `*ParseError` into a `skipped` warning. The warning takes `Msg` as its message and `Line` as its line. Some errors return in both modes, because they affect the whole file. An example is invalid JSON.

## CLI exit codes

The CLI maps an error to an exit code by the phase in which it occurs, not by its type.

| Code | Meaning | When |
|---:|:--- |:--- |
| 0 | success | no input failed, no difference was found and no rule was broken |
| 1 | result | `diff` found a difference, or `validate` found a broken rule. Not an error |
| 2 | usage | a flag parse error, an unknown command, no input, every check before the first read, and every error before the input loop starts. Example: `Validate()` of the options that the CLI built returns an error that matches `ErrInvalidArgument`. So a `--mask-words` file with no word or a bad word exits 2 |
| 3 | file | any error while one input is read, edited or written, whatever its type. A side file that is missing or does not parse, such as the reference of `sync`. An output file that the CLI cannot create. Any other error outside the input loop |
| 130 | interrupt | Ctrl-C or SIGTERM stopped the run. The finished outputs stay |

- **Precedence**: 130 wins over 3, and 3 wins over 1. A run where one input failed and another gave a result exits 3.
- **Message**: for a failed input the CLI prints `LABEL: MESSAGE` on stderr. LABEL is the input path as given, or `stdin`.
- **Lenient hint**: after an input fails in strict mode with a `*ParseError`, the CLI prints `Pass --lenient to skip or repair broken cues.` on stderr. It skips the hint for a format that ignores lenient mode. That is the 4 chapter formats, see [chapters.md](chapters.md).
- **Advice**: the CLI maps the `Option` field of an error to its own flag text. Example: `WriteOptions.MicroDVD.FrameRate` becomes `Pass --fps or --output-fps.`. It maps a sentinel in `Err` the same way.
