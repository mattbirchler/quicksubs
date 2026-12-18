# quicksubs

Transcribe audio and video files from your Mac's command line, using Apple's
on-device speech engine or, optionally, OpenAI Whisper, NVIDIA Parakeet, or
Cohere Transcribe.
`quicksubs` is the CLI companion to
[Quick Subtitles](https://quickstuff.app), a Mac app for turning audio and
video into transcripts and subtitle files.

Everything runs on-device. Your audio never leaves your Mac (the only
exception is the optional `--clean-up` flag, which sends the finished
transcript text to Google Gemini using your own API key).

## Pricing

quicksubs is completely free: unlimited transcriptions, no purchase required.
You do not need the Quick Subtitles Mac app to use it.

## Install

```sh
brew install mattbirchler/tap/quicksubs
```

Requires macOS 26 (Tahoe) or later.

## Usage

```sh
quicksubs episode.mp3                    # transcript next to the input as .txt
quicksubs episode.mp3 -f srt -f vtt      # subtitle files instead
quicksubs video.mp4 -o ~/Transcripts/    # write into a directory
quicksubs video.mp4 -f srt --translate es,de   # also write Spanish and German subtitles
quicksubs video.mp4 -f srt --burn-in     # also save a copy with subtitles in the picture
quicksubs episode.mp3 --engine whisper   # use OpenAI Whisper instead of Apple
quicksubs episode.mp3 --engine parakeet-ultra   # use NVIDIA Parakeet Ultra, the fastest
quicksubs episode.mp3 --engine cohere    # use Cohere Transcribe
quicksubs episode.mp3 --clean-up         # AI pass that fixes transcription errors
quicksubs episode.mp3 --json -q          # silent run, JSON result on stdout
quicksubs bench episode.mp3 --runs 10    # measure transcription speed
quicksubs models                         # list downloaded models and their sizes
```

There are three subcommands, `transcribe`, `bench`, and `models`. `transcribe` is the
default, so `quicksubs episode.mp3` and `quicksubs transcribe episode.mp3` are
the same command and every existing script keeps working.

Run `quicksubs --help` for every flag, or `quicksubs bench --help` for the
benchmark options.

Progress goes to stderr and results go to stdout, so it pipes cleanly. In a
real terminal you get a live progress bar with a percentage, a real-time
multiplier, and an ETA. When output is piped, that collapses to one plain line
per 10% so logs stay readable. Color follows `NO_COLOR` and your terminal's
capabilities.

With `--json` you get a machine-readable summary:

```json
{
  "audioDurationSeconds" : 1912.4,
  "cleanUp" : { "correctionsApplied" : 3, "error" : null, "requested" : true },
  "engine" : "apple",
  "input" : "/Users/you/episode.mp3",
  "outputs" : [ "/Users/you/episode.srt" ],
  "wordCount" : 4321
}
```

## Formats

Pick one or more output formats with `-f`:

| Format | Flag | Notes |
| --- | --- | --- |
| Plain text | `-f txt` (default) | The transcript as text |
| SubRip | `-f srt` | Subtitles |
| WebVTT | `-f vtt` | Subtitles |
| JSON | `-f json` | Segments with word-level timing |
| Markdown | `-f md` | |
| Word | `-f docx` | |

## Subtitle presets

`--preset` shapes SRT and VTT files for where they are going:

| Preset | Shape |
| --- | --- |
| `youtube` | Two lines of up to 42 characters, at most 6 seconds on screen |
| `broadcast` | Two lines of up to 42 characters, at most 7 seconds, with a short gap between cues |
| `vertical` | One short line of up to 22 characters, for Reels, Shorts, and TikTok |
| `classic` | One long line of up to 120 characters, the way quicksubs 1.6 and earlier wrote subtitles |
| `custom` | The custom style you set in the Quick Subtitles app |

Without `--preset`, quicksubs uses the app's setting if the app is installed,
and `youtube` otherwise. `--max-chars` and `--max-lines` override the preset's
characters per line and lines per subtitle.

```sh
quicksubs short.mp4 -f srt --preset vertical
quicksubs talk.mp4 -f srt --preset youtube --max-chars 36
```

## Translation

`--translate` also writes every format you asked for in other languages,
translated on your Mac with Apple's Translation. The timing carries over, so
each language is a real subtitle file.

```sh
quicksubs video.mp4 -f srt --translate es,de,ja
```

That writes `video.srt`, `video.es.srt`, `video.de.srt`, and `video.ja.srt`.
If a language is not installed yet, add it in System Settings > General >
Language & Region > Translation Languages.

## Burned-in subtitles

`--burn-in` also saves a copy of a video with the subtitles in the picture,
as `name.subtitled.mp4`. Add `--burn-in-language` to use one of your
`--translate` languages instead of the original.

```sh
quicksubs video.mp4 -f srt --burn-in
quicksubs video.mp4 -f srt --translate es --burn-in --burn-in-language es
```

## Engines

Pick the speech engine with `--engine`:

| Engine | Flag | Notes |
| --- | --- | --- |
| Apple SpeechAnalyzer | `--engine apple` (default) | On-device, no download |
| OpenAI Whisper | `--engine whisper` | Highest accuracy, about 626 MB model |
| NVIDIA Parakeet Ultra | `--engine parakeet-ultra` | Fastest, and the recommended Parakeet, 25 languages, about 632 MB model |
| NVIDIA Parakeet V3 | `--engine parakeet` | Just as fast but less accurate than Ultra, about 480 MB model |
| NVIDIA Parakeet V2 | `--engine parakeet-v2` | English only, about 400 MB model |
| Cohere Transcribe 2 Nano | `--engine cohere` | Built for accuracy, 14 languages, about 510 MB model |

The first Whisper, Parakeet, or Cohere run downloads that engine's model once and
reuses it on every later run. If the Quick Subtitles Mac app has already
downloaded the model, quicksubs reuses that copy instead of downloading a
second one. Setting `QUICKSUBS_NO_APP_SETTINGS=1` skips reusing the app's copy
(see Configuration) and downloads quicksubs' own.

Parakeet Ultra (new in 1.9.0) is a more accurate version of Parakeet V3 that
runs at the same speed. `--engine parakeet` still means V3, so existing scripts
keep working the way they did.

Whisper also works on several parts of a file at once as of 1.9.0, up to 8
depending on your Mac. Set `QUICKSUBS_WHISPER_CHUNKS=1` to go back to one at a
time.

Parakeet transcribes several stretches of a long file at the same time, up to
4 depending on your Mac, and the transcript is the same either way. Set
`QUICKSUBS_PARAKEET_CHUNKS=1` to go back to one at a time. Long files are also
decoded in the background while transcription is already under way; set
`QUICKSUBS_PARAKEET_DECODE_FIRST=1` to decode the whole file first instead.

Cohere (new in 1.8.0) is the one to try when names, numbers, and punctuation
matter more than raw speed. It covers Arabic, Chinese, Dutch, English, French,
German, Greek, Italian, Japanese, Korean, Polish, Portuguese, Spanish, and
Vietnamese. The first run after the download takes about 30 seconds while
macOS gets the model ready, and it's quick after that. By default it writes a
clean transcript, without the "uh"s and repeated words; set
`QUICKSUBS_COHERE_VERBATIM=1` to keep them.

`--locale` sets the spoken language, as a language (`de`) or a full locale
(`en-US`). Left off, Apple uses your system language, and Whisper, Parakeet,
and Cohere detect the language on their own.

`quicksubs models` lists the Whisper, Parakeet, and Cohere models on disk and how much
space they take. `quicksubs models delete <model>` (or `all`) removes them.

Not sure which one to pick on your Mac? Benchmark them (see below).

## AI clean-up

`--clean-up` runs the finished transcript through Google Gemini to fix
misheard words, names, and punctuation. It is bring-your-own-key: get a free
Gemini API key at [Google AI Studio](https://aistudio.google.com/app/apikey).
This is the one part of quicksubs that uses the network.

```sh
quicksubs episode.mp3 --clean-up --api-key "$GEMINI_KEY"
quicksubs episode.mp3 --clean-up --model gemini-4-neon
```

Pick the model with `--model`. Anything Gemini currently offers will work; the
models the Quick Subtitles app ships with are:

| Model | Notes |
| --- | --- |
| `gemini-3.8-flash` | Default. |
| `gemini-3.5-flash-lite` | |
| `gemini-4-hydrogen` | |
| `gemini-4-argon` | |
| `gemini-4-neon` | |
| `gemini-4-carbon` | |

`--provider` exists for future providers but only accepts `gemini` today.

If the clean-up pass fails, your transcript files are still written and
quicksubs exits with code 3, so a script can retry just that step.

## Benchmarking

`quicksubs bench` transcribes one file over and over and reports how fast your
Mac did it. It was built for comparing machines and engines: run the same file
on a MacBook Air and a Mac Studio, export both CSVs, and graph them together.

```sh
quicksubs bench episode.mp3
quicksubs bench episode.mp3 --runs 20 --engine apple --engine parakeet-ultra --csv results.csv
quicksubs bench episode.mp3 --runs 30 --cooldown 15   # look for thermal throttling
```

| Option | Default | Meaning |
| --- | --- | --- |
| `--runs <n>` | 5 | Measured runs per engine (1 to 50). |
| `--warmup <n>` | 1 | Unmeasured warmup runs per engine (0 to 10). |
| `--engine <e>` | apple | `apple`, `whisper`, `parakeet-ultra`, `parakeet`, `parakeet-v2`, or `cohere`. Repeat to test several. |
| `--cooldown <s>` | 0 | Seconds to pause between runs (0 to 600). |
| `--locale <id>` | auto | Same as `transcribe`. |
| `--csv <path>` | none | Write a results CSV. |
| `--json` | off | Machine-readable report on stdout. |
| `--quiet`, `-q` | off | Suppress per-run output. |

Transcripts are discarded; only the timings are kept. There is no `--format`,
`--output`, or `--clean-up` here.

### How it measures

- Audio conversion happens once, before any runs, so a measured timing only
  ever covers the speech engine.
- The first run pays for model load and cache warming on every machine, so it
  is a warmup by default and excluded from the statistics.
- Engines run one at a time, all runs of one before the next, so one engine's
  heat does not land in another engine's numbers.
- Each run records words per second, elapsed seconds, real-time factor, peak
  and end thermal state, and peak and mean die temperature where the Mac
  exposes sensors.

### Output

Each run prints as it finishes, so a Ctrl-C still leaves usable data on
screen, followed by a summary per engine:

```
🏎️ Benchmarking episode.mp3 · NVIDIA Parakeet TDT V3 · 5 run(s) + 1 warmup
🎧 Audio duration: 412.0s

  warmup    101.7 w/s    4.05s   101.7x    71°C  nominal
  run  1    103.4 w/s    3.99s   103.2x    78°C  nominal
  run  2    102.8 w/s    4.01s   102.7x    81°C  fair

SUMMARY
  engine      runs    mean     min     max      sd  median
  parakeet       5   102.6    99.1   103.4    1.70   102.8
             ⚠️  thermal state reached fair, peak die 81°C
```

The warning line appears when the numbers look like throttling rather than
noise: the machine left a nominal thermal state, or throughput fell by 5% or
more from the first third of runs to the last third.

### CSV and JSON

`--csv` writes one row per run, including warmups, with every row carrying the
full device, file, and version context:

```
device_model,os_version,cpu_cores,memory_gb,engine,file_name,file_sha256,
audio_seconds,run,is_warmup,words_per_second,seconds,realtime_factor,
elapsed_since_start,thermal_state,thermal_state_peak,die_temp_peak_c,
die_temp_mean_c,word_count,failure,quicksubs_version
```

That redundancy is deliberate: merging results from several Macs is just
`cat a.csv b.csv`, and no row can lose track of where it came from. The
`file_sha256` column is how two machines prove they benchmarked the same file.

`--json` prints the same data as one object (context, requested settings,
per-engine stats, and every run) on stdout, leaving the human-readable table
on stderr.

A single failed run is recorded and skipped rather than ending the benchmark.
If every run of every engine fails, quicksubs exits with code 2.

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | Success |
| 1 | Bad input or usage error |
| 2 | Transcription failed (or every benchmark run failed) |
| 3 | AI clean-up failed (transcript files were still written) |

Exit code 3 means your transcript is fine and on disk; only the optional AI
pass failed, so scripts can retry just that part.

## Configuration

Settings resolve as: flag, then environment variable, then (if you also use
the Quick Subtitles app) the app's saved settings.

| Setting | Flag | Environment variable |
| --- | --- | --- |
| Gemini API key | `--api-key` | `QUICKSUBS_GEMINI_KEY` |
| Gemini model | `--model` | `QUICKSUBS_GEMINI_MODEL` |

Notes:

- The first time quicksubs falls back to the app's settings, macOS asks for
  permission to read data from other apps. Allowing it means your in-app
  API key and custom vocabulary carry over automatically. Set
  `QUICKSUBS_NO_APP_SETTINGS=1` to skip the app-settings lookup entirely
  (recommended for cron jobs and CI).
- With the Quick Subtitles app installed, your custom vocabulary
  (Settings > Speech) is applied to CLI transcriptions too. Benchmark runs
  ignore it, so timings are not affected by your term list.
- `NO_COLOR=1` turns off the colored progress bar. Dumb terminals and piped
  output already skip it.

## Automation examples

Transcribe every audio file dropped into a folder:

```sh
for f in ~/Podcasts/inbox/*.mp3; do
  quicksubs "$f" -f srt -f txt -o ~/Podcasts/transcripts/ -q
done
```

Get just the SRT path for the next step in a pipeline:

```sh
srt=$(quicksubs episode.mp3 -f srt --json -q | jq -r '.outputs[0]')
```

Find the fastest engine on this Mac:

```sh
quicksubs bench episode.mp3 --engine apple --engine whisper --engine parakeet-ultra \
  --runs 5 --json -q | jq -r '.stats | max_by(.mean) | .engine'
```

## About this repository

This repository hosts releases and documentation for the quicksubs binary.
The CLI shares its transcription pipeline with the Quick Subtitles Mac app,
whose source is not public.
