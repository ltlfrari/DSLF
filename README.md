# DSLF - Data Set List Facility

DSLF is an ISPF application, written in REXX, that works much like the data set list of ISPF option 3.4, except that **you decide what is on the list** and it is kept from one session to the next.

- Browse, view, edit and search the data sets on your list
- Show the ISPF 3.4 list for a name or mask
- Arrange entries in your own order and divide them into blocks
- Keep several named lists and switch between them

> [!WARNING]
> ## CHANGE THE PANEL LIBRARY NAME BEFORE USE
>
> The exec `REXX/DSLF` is supplied with the placeholder **`hlq.DSLF.PANELS`** as the location of its panels. DSLF will not start until it is changed.
>
> **You must edit the exec** and change this line to the location of the panels, that is, the name of the data set that holds them on your system (`hlq` stands for your high-level qualifier):
>
> ```rexx
> plibdsn  = "hlq.DSLF.PANELS"
> ```

## Documentation

**Please read the [DSLF User Guide and Installation](DOC/DSLF%20User%20Guide%20and%20Installation.pdf) before installing or using DSLF.** Its section "How to Install DSLF" takes you through installation step by step; the rest covers every command and the messages.

## What is in this repository

| Directory | Contents | Where it goes on the mainframe |
|---|---|---|
| `REXX` | The `DSLF` exec | A library in your `SYSEXEC` or `SYSPROC` concatenation |
| `PANELS` | The ISPF panels and help panels | Your DSLF panel library |
| `DOC` | The user guide and installation instructions (PDF) | Stays on your PC |

Transfer the exec and panels as **text** (ASCII mode in FTP), so that they are converted to EBCDIC. Each file name is the member name.

Once installed, start DSLF from an ISPF command line with `TSO DSLF`.

## License

DSLF is Copyright © 2026 David E. Ellis. It is free to download, install, run, copy and modify for personal use or internal business purposes, including on commercial mainframe systems. You may not distribute it, or modified versions of it, to third parties without prior written permission. It is provided as is, without warranty.

This is only a summary. The [LICENSE](LICENSE) file has the full terms.
