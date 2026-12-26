# Release notes

<!-- do not remove -->

## 0.0.17

### Bug Fixes

- Preserve today's review and new-card limits during deck sync ([#28](https://github.com/AnswerDotAI/fastanki/pull/28)), thanks to [@jph00](https://github.com/jph00)


## 0.0.16

### New Features

- Reuse the authenticated client for collection and media sync ([#27](https://github.com/AnswerDotAI/fastanki/pull/27)), thanks to [@jph00](https://github.com/jph00)


## 0.0.15

### Bug Fixes

- Record media files that disappear during upload as deletions ([#26](https://github.com/AnswerDotAI/fastanki/pull/26)), thanks to [@jph00](https://github.com/jph00)


## 0.0.14

### Bug Fixes

- Preserve new-card insertion order during Anki sync ([#25](https://github.com/AnswerDotAI/fastanki/pull/25)), thanks to [@jph00](https://github.com/jph00)


## 0.0.13

### Bug Fixes

- Stop the local Anki sync server when startup times out ([#24](https://github.com/AnswerDotAI/fastanki/pull/24)), thanks to [@jph00](https://github.com/jph00)


## 0.0.12

### Bug Fixes

- Use the saved sync server when signing in again ([#23](https://github.com/AnswerDotAI/fastanki/pull/23)), thanks to [@jph00](https://github.com/jph00)


## 0.0.11

### Bug Fixes

- Preserve empty learning and relearning steps during AnkiWeb sync ([#22](https://github.com/AnswerDotAI/fastanki/pull/22)), thanks to [@jph00](https://github.com/jph00)


## 0.0.10

### New Features

- Upload valid media without rebuilding a batch when one file is invalid ([#21](https://github.com/AnswerDotAI/fastanki/pull/21)), thanks to [@jph00](https://github.com/jph00)


## 0.0.9

### Bug Fixes

- Download remaining media files when AnkiWeb returns a partial batch ([#20](https://github.com/AnswerDotAI/fastanki/pull/20)), thanks to [@jph00](https://github.com/jph00)


## 0.0.8

### Bug Fixes

- Preserve cards in other decks when removing a deck ([#19](https://github.com/AnswerDotAI/fastanki/pull/19)), thanks to [@jph00](https://github.com/jph00)


## 0.0.7

### New Features

- Add custom card creation to FastAnki skill using add_card ([#15](https://github.com/AnswerDotAI/fastanki/pull/15)), thanks to [@mattpagett](https://github.com/mattpagett)

### Bug Fixes

- Match deck names literally ([#18](https://github.com/AnswerDotAI/fastanki/pull/18)), thanks to [@jph00](https://github.com/jph00)
- Register unicase as first apsw connection hook ([#17](https://github.com/AnswerDotAI/fastanki/pull/17)), thanks to [@shuane](https://github.com/shuane)


## 0.0.6

### New Features

- Vendor Anki protos as serialized descriptors in a private pool to avoid clashing with the installed anki wheel ([#14](https://github.com/AnswerDotAI/fastanki/issues/14))


## 0.0.5

### Bugs Squashed

- Fix `del_card` -> `del_note` in skill exports and refresh README outputs ([#13](https://github.com/AnswerDotAI/fastanki/pull/13)), thanks to [@kafkasl](https://github.com/kafkasl)


## 0.0.4

### New Features

- Add media file sync: filename normalization, media db, zip wire format, and the full media sync state machine ([#11](https://github.com/AnswerDotAI/fastanki/issues/11))
- Allow fastanki operations in pyskills sandboxes ([#10](https://github.com/AnswerDotAI/fastanki/issues/10))


## 0.0.3

### New Features

- add pyskills ([#9](https://github.com/AnswerDotAI/fastanki/pull/9)), thanks to [@racheltho](https://github.com/racheltho)
- Rewrite from scratch using pure-python impl and local db schema ([#8](https://github.com/AnswerDotAI/fastanki/issues/8))
- adding cloze support ([#2](https://github.com/AnswerDotAI/fastanki/pull/2)), thanks to [@racheltho](https://github.com/racheltho)

### Bugs Squashed

- Normal sync returns 'No changes' ([#4](https://github.com/AnswerDotAI/fastanki/issues/4))


## 0.0.2

### New Features

- Add default dict, and support full sync ([#1](https://github.com/AnswerDotAI/fastanki/issues/1))


## 0.0.1

- Init release
