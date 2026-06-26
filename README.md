■■■ リポジトリ名 (Repository name) ■■■
picoCTF-bytemancy-1-solved


■■■ README.md (日本語版 / Japanese Version) ■■■
# picoCTF - bytemancy 1 (General Skills)

このリポジトリは、picoCTFの課題 **bytemancy 1** の解法を記録したものです。

## 問題概要
プログラムは、ASCII文字の `e`（10進数で101）をスペースなしで正確に1,751回送信することを要求します。ターミナルの文字数制限により手動のコピー＆ペーストでは失敗するため、自動化が必要です。

## 解法

Pythonの1行スクリプト（ワンライナー）と `nc`（netcat）をLinuxのパイプラインで組み合わせることで、正確なバイト列を確実に送信できます。

### 実行コマンド
```bash
python3 -c "print('e' * 1751)" | nc foggy-cliff.picoctf.net 54588
```

### 実行ログとフラグ
```text
user@host:~$ python3 -c "print('e' * 1751)" | nc foggy-cliff.picoctf.net 54588
⊹──────[ BYTEMANCY-1 ]──────⊹
☍⟐☉⟊☽☈⟁⧋⟡☍⟐☉⟊☽☈⟁⧋⟡☍⟐☉⟊☽☈⟁⧋⟡☍⟐

Send me ASCII DECIMAL 101 1751 times, side-by-side, no space.

☍⟐☉⟊☽☈⟁⧋⟡☍⟐☉⟊☽☈⟁⧋⟡☍⟐☉⟊☽☈⟁⧋⟡☍⟐
⊹─────────────⟡─────────────⊹
==> picoCTF{************************}
```

## フラグ
`picoCTF{************************}` (ネタバレ防止のため非表示)


■■■ README.md (英語版 / English Version) ■■■
# picoCTF - bytemancy 1 (General Skills)

This repository contains the solution for the picoCTF challenge **bytemancy 1**.

## Challenge Description
The program requires sending the ASCII character `e` (decimal 101) exactly 1,751 times without spaces. Manual copy-paste fails due to terminal character limits, so automation is required.

## Solution

Using a Python one-liner combined with `nc` (netcat) via a Linux pipe ensures the exact number of bytes are sent correctly.

### Command
```bash
python3 -c "print('e' * 1751)" | nc foggy-cliff.picoctf.net 54588
```

### Execution Log & Flag
```text
user@host:~$ python3 -c "print('e' * 1751)" | nc foggy-cliff.picoctf.net 54588
⊹──────[ BYTEMANCY-1 ]──────⊹
☍⟐☉⟊☽☈⟁⧋⟡☍⟐☉⟊☽☈⟁⧋⟡☍⟐☉⟊☽☈⟁⧋⟡☍⟐

Send me ASCII DECIMAL 101 1751 times, side-by-side, no space.

☍⟐☉⟊☽☈⟁⧋⟡☍⟐☉⟊☽☈⟁⧋⟡☍⟐☉⟊☽☈⟁⧋⟡☍⟐
⊹─────────────⟡─────────────⊹
==> picoCTF{************************}
```

## Flag
`picoCTF{************************}` (Hidden for spoilers)


■■■ WSL/Linuxのターミナルに貼り付けるコマンド (日本語版READMEを自動生成) ■■■
cat << 'EOF' > README.md
# picoCTF - bytemancy 1 (General Skills)

このリポジトリは、picoCTFの課題 **bytemancy 1** の解法を記録したものです。

## 問題概要
プログラムは、ASCII文字の `e`（10進数で101）をスペースなしで正確に1,751回送信することを要求します。ターミナルの文字数制限により手動のコピー＆ペーストでは失敗するため、自動化が必要です。

## 解法

Pythonの1行スクリプト（ワンライナー）と `nc`（netcat）をLinuxのパイプラインで組み合わせることで、正確なバイト列を確実に送信できます。

### 実行コマンド
```bash
python3 -c "print('e' * 1751)" | nc foggy-cliff.picoctf.net 54588
```

### 実行ログとフラグ
```text
user@host:~\$ python3 -c "print('e' * 1751)" | nc foggy-cliff.picoctf.net 54588
⊹──────[ BYTEMANCY-1 ]──────⊹
☍⟐☉⟊☽☈⟁⧋⟡☍⟐☉⟊☽☈⟁⧋⟡☍⟐☉⟊☽☈⟁⧋⟡☍⟐

Send me ASCII DECIMAL 101 1751 times, side-by-side, no space.

☍⟐☉⟊☽☈⟁⧋⟡☍⟐☉⟊☽☈⟁⧋⟡☍⟐☉⟊☽☈⟁⧋⟡☍⟐
⊹─────────────⟡─────────────⊹
==> picoCTF{************************}
```

## フラグ
`picoCTF{************************}` (ネタバレ防止のため非表示)
EOF
