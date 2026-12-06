<a id="INSTALLATION"></a>

## 第 17 章 從原始碼安裝

**目錄**

- [17.1. 需求](install-requirements.md)

- [17.2. 取得原始碼](install-getsource.md)

- [17.3. 以 Autoconf 與 Make 建置與安裝](install-make.md)
  - [17.3.1. 精簡版](install-make.md#install-short-make)

  - [17.3.2. 安裝程序](install-make.md#install-procedure-make)

  - [17.3.3. `configure` 選項](install-make.md#configure-options)

  - [17.3.4. `configure` 環境變數](install-make.md#configure-envvars)

- [17.4. 使用 Meson 建置與安裝](install-meson.md)
  - [17.4.1. 簡短版本](install-meson.md#install-short-meson)

  - [17.4.2. 安裝程序](install-meson.md#install-procedure-meson)

  - [17.4.3. `meson setup` 選項](install-meson.md#meson-options)

  - [17.4.4. `meson` 建置目標](install-meson.md#targets-meson)

- [17.5. 安裝後設定](install-post.md)
  - [17.5.1. 共用函式庫](install-post.md#install-post-shlibs)

  - [17.5.2. 環境變數](install-post.md#install-post-env-vars)

- [17.6. 受支援的平台](supported-platforms.md)

- [17.7. 特定平台注意事項](installation-platform-notes.md)
  - [17.7.1. AIX](installation-platform-notes.md#installation-notes-aix)

  - [17.7.2. Cygwin](installation-platform-notes.md#installation-notes-cygwin)

  - [17.7.3. macOS](installation-platform-notes.md#installation-notes-macos)

  - [17.7.4. MinGW](installation-platform-notes.md#installation-notes-mingw)

  - [17.7.5. Solaris](installation-platform-notes.md#installation-notes-solaris)

  - [17.7.6. Visual Studio](installation-platform-notes.md#installation-notes-visual-studio)

<a id="id-1.6.4.2"></a>

本章說明如何使用原始碼發行版安裝
PostgreSQL。如果你要安裝的是預先封裝好的發行版，
例如 RPM 或 Debian 套件，請略過本章，
改為參閱[第 16 章](../install-binaries/README.md)。

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/installation.html)（原文版本：19.0；核對日期：2026-12-06）
