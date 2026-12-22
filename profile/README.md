<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/team-mirae/team-mirae/main/assets/logos/lockup-horizontal-on-ink.svg">
    <img src="https://raw.githubusercontent.com/team-mirae/team-mirae/main/assets/logos/lockup-horizontal.svg" alt="Mirae Research" width="320">
  </picture>
</p>

<p align="center"><strong>Software for a better tomorrow.</strong></p>

<p align="center">
  We build in three fields: private networks you run yourself, input methods for every language you type, and the firmware inside the keyboard.
</p>

<p align="center">
  <a href="https://teammirae.com">teammirae.com</a> · <a href="https://subspace.tokyo">subspace.tokyo</a> · <a href="mailto:company@teammirae.com">company@teammirae.com</a>
</p>

| Field | Product | |
| --- | --- | --- |
| [Cybersecurity](#cybersecurity) | [**subspace**](https://subspace.tokyo) | A mesh VPN you run yourself |
| [Linguistics](#linguistics) | [**bada**](https://github.com/team-mirae/bada) | The universal input method |
| [Integrated](#integrated) | [**ikarosu**](https://github.com/team-mirae/ikarosu) | Custom firmware for HHKB keyboards |

---

## Cybersecurity

<table>
  <tr>
    <td width="88" align="center" valign="top">
      <a href="https://github.com/team-mirae/subspace"><img src="https://raw.githubusercontent.com/team-mirae/subspace/main/brand/mark-tile.svg" width="64" height="64" alt="subspace"></a>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/team-mirae/subspace">subspace</a></h3>
      A mesh VPN you run yourself. It connects laptops, servers and containers in one private network over WireGuard, with a post-quantum key exchange (P-521 and ML-KEM-1024 together), sign-in with security keys, trust zones and SSH by identity. Every part runs on your own hosts; there is no hosted service. Nodes run on macOS (Apple silicon) and Linux. Written in Go with the standard library and nothing else. BSD-2-Clause.
      <br><br>
      <a href="https://subspace.tokyo">Website</a> · <a href="https://github.com/team-mirae/subspace">Source</a> · <a href="https://github.com/team-mirae/subspace/blob/main/docs/setup.md">Set up a network</a>
      <br><br>
      <sub>subspace is young and has had no independent security audit. <a href="https://github.com/team-mirae/subspace/blob/main/SECURITY.md">Read this before you rely on it.</a></sub>
    </td>
  </tr>
  <tr>
    <td width="88" align="center" valign="top">
      <a href="https://github.com/team-mirae/subspace-compatible"><img src="https://raw.githubusercontent.com/team-mirae/subspace/main/brand/mark-tile.svg" width="64" height="64" alt="subspace-compatible"></a>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/team-mirae/subspace-compatible">subspace-compatible</a></h3>
      The interface contract of subspace: every wire format, API, signature and timing rule, release by release, with test vectors. Written so that a person or an agent can build one part of subspace from these documents alone and have it work with the rest. BSD-2-Clause.
    </td>
  </tr>
</table>

## Linguistics

<table>
  <tr>
    <td width="88" align="center" valign="top">
      <a href="https://github.com/team-mirae/bada"><img src="https://raw.githubusercontent.com/team-mirae/bada/dev-latest/docs/logo/bada-icon.svg" width="64" height="64" alt="bada"></a>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/team-mirae/bada">bada</a> <sub>바다 · バダ</sub></h3>
      The universal input method: Korean, Japanese and English on JIS keyboards. One engine, a harness for macOS, Windows, Linux (Fcitx5) and the web, and a command line. Engines and harnesses talk through the open <a href="https://github.com/team-mirae/bada/blob/dev-latest/docs/bada-compatible-v2.md">bada-compatible</a> standard. MIT.
      <br><br>
      <a href="https://bada.teammirae.com">Try it in a browser</a> · <a href="https://github.com/team-mirae/bada/releases">Releases</a>
    </td>
  </tr>
</table>

**Predecessors.** bada grew out of these and replaces them. They stay available as they are.

| | |
| --- | --- |
| [**bada ime**](https://github.com/team-mirae/bada-ime) | The first generation, for macOS, on [bada-compatible v1](https://github.com/team-mirae/bada-compatible) |
| [**pado ime**](https://github.com/team-mirae/pado-ime) | bada ime on Windows, hosted by [bada-windows](https://github.com/team-mirae/bada-windows) |
| [**ara ime**](https://github.com/team-mirae/ara-ime) | bada ime on Linux (Fcitx5 and IBus), hosted by [bada-linux](https://github.com/team-mirae/bada-linux) |
| [**JIS Moonshot**](https://github.com/team-mirae/jis-moonshot) | Korean, English and Japanese kana from one JIS keyboard, read at the same time |
| [**JIS Korean**](https://github.com/team-mirae/jis-korean) | Korean 2-set for JIS keyboards, and the keys only JIS has |
| [**uim-mobile**](https://github.com/team-mirae/uim-mobile) | A touch keyboard for English, Korean and Japanese, Android first |

## Integrated

<table>
  <tr>
    <td width="88" align="center" valign="top">
      <a href="https://github.com/team-mirae/ikarosu">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/team-mirae/.github/main/profile/assets/ikarosu-icon-dark.svg">
          <img src="https://raw.githubusercontent.com/team-mirae/.github/main/profile/assets/ikarosu-icon-light.svg" width="64" height="64" alt="ikarosu">
        </picture>
      </a>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/team-mirae/ikarosu">ikarosu</a> <sub>イカロス</sub></h3>
      Custom firmware for the HHKB Professional HYBRID Type-S (JIS). True NKRO over USB, a US-ANSI compatibility mode that keeps JIS legends faithful, Bluetooth with up to four hosts, physical-presence confirmation before keymap writes, and direct language-key delivery to bada. Remap with the <a href="https://ikarosu.teammirae.com">official tool</a> or any Vial-compatible tool. MIT.
      <br><br>
      <a href="https://github.com/team-mirae/ikarosu">Install</a> · <a href="https://ikarosu.teammirae.com">Remap in a browser</a> · <a href="https://github.com/team-mirae/ikarosu/blob/main/CAUTION.md">Read before installing</a>
    </td>
  </tr>
  <tr>
    <td width="88" align="center" valign="top">
      <a href="https://github.com/team-mirae/ikarosu-studio">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/team-mirae/.github/main/profile/assets/ikarosu-studio-icon-dark.svg">
          <img src="https://raw.githubusercontent.com/team-mirae/.github/main/profile/assets/ikarosu-studio-icon-light.svg" width="64" height="64" alt="ikarosu-studio">
        </picture>
      </a>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/team-mirae/ikarosu-studio">ikarosu-studio</a> <sub>イカロスStudio</sub></h3>
      ikarosu for the HHKB Studio (JIS, PD-ID120), written clean-room. In progress: it types, with profiles, US-ANSI mode, NKRO, bada-tide and Vial; the pointing stick, gesture pads and Bluetooth are still to come. MIT.
      <br><br>
      <a href="https://github.com/team-mirae/ikarosu-studio/blob/main/CAUTION.md">Read before installing</a>
    </td>
  </tr>
  <tr>
    <td width="88" align="center" valign="top">
      <a href="https://github.com/team-mirae/ikarosu-rc1">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/team-mirae/.github/main/profile/assets/ikarosu-rc1-icon-dark.svg">
          <img src="https://raw.githubusercontent.com/team-mirae/.github/main/profile/assets/ikarosu-rc1-icon-light.svg" width="64" height="64" alt="ikarosu-rc1">
        </picture>
      </a>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/team-mirae/ikarosu-rc1">ikarosu-rc1</a> <sub>イカロスRC1</sub></h3>
      ikarosu for the REALFORCE RC1 (JIS, C1HJ). Stub: there is nothing to install yet, and the research so far lives in <a href="https://github.com/team-mirae/openhhkb/tree/main/analysis/realforce-rc1-jis">openhhkb</a>. MIT.
    </td>
  </tr>
</table>

Related: [openhhkb](https://github.com/team-mirae/openhhkb), open-source tools for HHKB and REALFORCE keyboards, and [hhkb-hardware](https://github.com/team-mirae/hhkb-hardware), in-depth hardware breakdowns of HHKB models. Both CC0.

<sub>HHKB is a trademark of PFU Limited, REALFORCE of Topre Corporation, and WireGuard of Jason A. Donenfeld. Our projects are not affiliated with or endorsed by any of them.</sub>

## Also from us

<table>
  <tr>
    <td width="88" align="center" valign="top">
      <a href="https://github.com/team-mirae/zenteru"><img src="https://raw.githubusercontent.com/team-mirae/zenteru/main/docs/logo.png" width="64" height="64" alt="zenteru"></a>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/team-mirae/zenteru">zenteru</a> <sub>젠테루 · ゼンテール</sub></h3>
      A macOS terminal with first-class 全角 (zenkaku) support, rendered with Metal. 한글, 日本語 and other wide characters take two cells everywhere, from the grid and cursor to IME preedit and selection. Chrome-style tabs, editing by <a href="https://github.com/team-mirae/zencode">zencode</a> letterblocks, and an iTerm2-style Python plugin API. MIT.
      <br><br>
      <a href="https://github.com/team-mirae/zenteru#install">Install</a> · <a href="https://github.com/team-mirae/zenteru/releases">Releases</a> · <a href="https://github.com/team-mirae/zenteru-plugins">Plugins</a>
    </td>
  </tr>
  <tr>
    <td width="88" align="center" valign="top">
      <a href="https://github.com/team-mirae/kibodo">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/team-mirae/.github/main/profile/assets/kibodo-icon-dark.svg">
          <img src="https://raw.githubusercontent.com/team-mirae/.github/main/profile/assets/kibodo-icon-light.svg" width="64" height="64" alt="kibodo">
        </picture>
      </a>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/team-mirae/kibodo">kibodo</a></h3>
      Adaptive touch-typing lessons drawn on the keyboard you own: the HHKB Professional JP, the REALFORCE RC1 JIS, and their equivalents, with Control left of A. Modern and classic English word lists, real code from bada, and public-domain literature. Raw CPM, optional passkey accounts, no ads. Based on <a href="https://github.com/aradzie/keybr.com">keybr.com</a>. AGPL-3.0.
      <br><br>
      <a href="https://kibodo.teammirae.com">Start typing</a>
    </td>
  </tr>
</table>

## Utilities for everyone

| | |
| --- | --- |
| [**musica**](https://musica.teammirae.com) | A classical score editor built for agents. Sessions need no account: open the app, connect your agent to the MCP server (`https://musica.teammirae.com/mcp`), and compose together. Includes an engraver, an organ synthesis engine and the open [`.musica`](https://github.com/team-mirae/musica-file) file format (CC0). [Source](https://github.com/team-mirae/musica) |
| [**markdown.teammirae.com**](https://markdown.teammirae.com) | A private Markdown editor with live preview. Documents stay in your browser: no server, no account, no upload. GitHub-flavoured Markdown, export to `.md`, `.html` or PDF, works offline. [Source](https://github.com/team-mirae/markdown) (CC0) |
| [**translate-en-ko**](https://github.com/team-mirae/translate-en-ko) | An agent skill for translating between English and Korean in three tones: Business Formal (사업보고서 / 10-K), Business Daily (business brief / sell-side note) and Internet Casual (음슴체). Installs into any agent's skills directory with one shell command. CC0 |

## Brand assets

| | |
| --- | --- |
| [**team-mirae**](https://github.com/team-mirae/team-mirae) | Corporate identity of Mirae Research: guidelines, design tokens and logo files (EN, 국문, 日本語) |
| [**icx**](https://github.com/team-mirae/icx) | Brand identity of Inner Circle Excavations `<ICX>`, an EVE Online alliance. Homepage: [icx.teammirae.com](https://icx.teammirae.com) |

Brand assets are public for reference, not open source. Use them only as each repository's usage policy allows.

## AI policy

Repositories and resources under MIT, Apache 2.0, BSD, CC0 or another permissive license (such as ISC, Unlicense or CC BY) may be used freely for AI, including machine learning, LLM pre-training and fine-tuning, and reinforcement learning. The license's own terms, such as keeping copyright notices, still apply.

In repositories under a copyleft license such as GPL, the same applies to the code Mirae Research wrote. Code by others in those repositories stays under its original license, and this policy grants nothing for it.

Anything under a proprietary license, including all rights reserved, needs written consent from Mirae Research before any AI use.

---

<sub>Mirae Research (미래 리서치) is a registered business in South Korea. 미래 리서치 · 사업자등록번호 726-15-02574</sub>
