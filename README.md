# vim

![License](https://img.shields.io/github/license/svetlyobg/vim)
![GitHub repo size](https://img.shields.io/github/repo-size/svetlyobg/vim)
![GitHub top language](https://img.shields.io/github/languages/top/svetlyobg/vim)
![GitHub language count](https://img.shields.io/github/languages/count/svetlyobg/vim)
![GitHub pull requests](https://img.shields.io/github/issues-pr/svetlyobg/vim)
![GitHub issues](https://img.shields.io/github/issues/svetlyobg/vim)
![Twitter Follow](https://img.shields.io/twitter/follow/svkosev?style=social)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2)](https://www.linkedin.com/in/svetlozar-kosev-m-sc-it-278058144/)

[Български](#български) · [English](#english)

---

## Български

Колекция от Vim конфигурационни файлове (`.vimrc`), мениджъра за плъгини `pathogen.vim` и бележки / справочник с Vim команди на български език.

### Какво съдържа хранилището

- **Конфигурации (`.vimrc`):**
  - `new/.vimrc` — олекотена конфигурация с автоматично отстъпване (`filetype indent on`, `ai`), поддръжка на мишка (`mouse=a`), инкрементално и smart-case търсене, потвърждение при незаписани промени (`confirm`), номерация и относителна номерация на редовете, `wildmenu`, оцветяване на синтаксиса и тема `molokai`.
  - `vimrc/.vimrcLinuxDex` — конфигурация с Pathogen (`pathogen#infect()`), номерация на редовете, `tabstop=4`, маркер на 80-а колона (`colorcolumn=80`), настройки за Syntastic и автоматично стартиране / превключване на NERDTree (`<C-n>`).
  - `vimrc/.vimrcLinuxLaptop` — конфигурация с Vundle (`VundleVim/Vundle.vim`, `mattn/emmet-vim`) и NeoBundle (`Shougo/neobundle.vim`, `scrooloose/nerdtree`, `easymotion/vim-easymotion`), 4-интервално отстъпване и съкращение за затваряне на фигурни скоби.
- **Плъгин мениджър:**
  - `vimrc/autoload/pathogen.vim` — `pathogen.vim` v2.4 (от Tim Pope) за зареждане на плъгини от `~/.vim/bundle`.
- **Бележки и ресурси:**
  - `уроци/01.md` — справочник за Vim на български: режими, работа с файлове, общи команди, навигация в Normal режим, режими на вмъкване, изтриване и замяна, търсене, регистри, маркери, прозорци и буфери.
  - `уроци/vim-themes` — връзка към генератора на Vim теми Vivify.

### Структура

```text
vim/
├── new/
│   ├── .vimrc
│   └── tut
├── vimrc/
│   ├── autoload/
│   │   └── pathogen.vim
│   ├── .vimrcLinuxDex
│   └── .vimrcLinuxLaptop
├── уроци/
│   ├── 01.md
│   └── vim-themes
├── .gitignore
├── LICENSE
└── README.md
```

### Изисквания

- Инсталиран **Vim**.
- За `new/.vimrc` — инсталирана цветова тема `molokai`.
- За `vimrc/.vimrcLinuxDex` — `pathogen.vim` и плъгините Syntastic и NERDTree в `~/.vim/bundle/`.
- За `vimrc/.vimrcLinuxLaptop` — Vundle и/или NeoBundle заедно с описаните в файла плъгини.

### Употреба

Копирайте избрания `.vimrc` файл в домашната си директория:

```bash
# Пример с олекотената конфигурация
cp new/.vimrc ~/.vimrc

# Пример с Pathogen конфигурацията
mkdir -p ~/.vim/autoload ~/.vim/bundle
cp vimrc/autoload/pathogen.vim ~/.vim/autoload/pathogen.vim
cp vimrc/.vimrcLinuxDex ~/.vimrc
```

Справочникът с команди може да се отвори директно в GitHub или локално във Vim:

```bash
vim уроци/01.md
```

### Бележки

- Плъгините, описани в `vimrc/.vimrcLinuxDex` и `vimrc/.vimrcLinuxLaptop` (Syntastic, NERDTree, Vundle, NeoBundle, Emmet, EasyMotion), както и темата `molokai` за `new/.vimrc`, не са включени в хранилището и трябва да се инсталират отделно.

### Лиценз

Този проект е лицензиран под [MIT лиценз](LICENSE). Файлът `vimrc/autoload/pathogen.vim` е външен скрипт от Tim Pope.

---

## English

A collection of personal Vim configuration files (`.vimrc`), the `pathogen.vim` plugin loader, and a Bulgarian Vim command cheat sheet / notes.

### What's Inside

- **Configurations (`.vimrc`):**
  - `new/.vimrc` — lightweight config with auto-indent (`filetype indent on`, `ai`), mouse support (`mouse=a`), incremental and smart-case search, save prompts (`confirm`), line & relative line numbers, `wildmenu`, syntax highlighting, and the `molokai` colorscheme.
  - `vimrc/.vimrcLinuxDex` — config using Pathogen (`pathogen#infect()`), line & relative line numbers, `tabstop=4`, an 80-column guide (`colorcolumn=80`), Syntastic statusline/checks, and NERDTree auto-start + `<C-n>` toggle.
  - `vimrc/.vimrcLinuxLaptop` — config referencing Vundle (`VundleVim/Vundle.vim`, `mattn/emmet-vim`) and NeoBundle (`Shougo/neobundle.vim`, `scrooloose/nerdtree`, `easymotion/vim-easymotion`), 4-space indentation, and a `{` auto-close mapping.
- **Plugin Loader:**
  - `vimrc/autoload/pathogen.vim` — `pathogen.vim` v2.4 (by Tim Pope) for loading plugins from `~/.vim/bundle`.
- **Notes & Links:**
  - `уроци/01.md` — Vim cheat sheet in Bulgarian covering modes, file operations, general commands, Normal-mode navigation, Insert modes, deletion & substitution, search, registers, marks, and windows/buffers.
  - `уроци/vim-themes` — link to the Vivify Vim colorscheme editor.

### Structure

```text
vim/
├── new/
│   ├── .vimrc
│   └── tut
├── vimrc/
│   ├── autoload/
│   │   └── pathogen.vim
│   ├── .vimrcLinuxDex
│   └── .vimrcLinuxLaptop
├── уроци/
│   ├── 01.md
│   └── vim-themes
├── .gitignore
├── LICENSE
└── README.md
```

### Requirements

- **Vim** installed.
- For `new/.vimrc` — the `molokai` colorscheme installed.
- For `vimrc/.vimrcLinuxDex` — `pathogen.vim` plus Syntastic and NERDTree installed under `~/.vim/bundle/`.
- For `vimrc/.vimrcLinuxLaptop` — Vundle and/or NeoBundle along with the referenced plugins.

### Usage

Copy the `.vimrc` variant you want to your home directory:

```bash
# Example using the lightweight config
cp new/.vimrc ~/.vimrc

# Example using the Pathogen config
mkdir -p ~/.vim/autoload ~/.vim/bundle
cp vimrc/autoload/pathogen.vim ~/.vim/autoload/pathogen.vim
cp vimrc/.vimrcLinuxDex ~/.vimrc
```

Read the Bulgarian Vim cheat sheet directly on GitHub or open it in Vim:

```bash
vim уроци/01.md
```

### Notes

- Third-party plugins referenced in `vimrc/.vimrcLinuxDex` and `vimrc/.vimrcLinuxLaptop` (Syntastic, NERDTree, Vundle, NeoBundle, Emmet, EasyMotion) and the `molokai` colorscheme for `new/.vimrc` are not bundled in this repo and must be installed separately.

### License

This project is licensed under the [MIT License](LICENSE). `vimrc/autoload/pathogen.vim` is a third-party script by Tim Pope.
