---
title: Deep links
description: Create Mankai links to add sources, open manga details, or configure sync.
sidebar:
  order: 7
---

Mankai uses the `mankai://` scheme for deep links. The host determines which action the app takes.

| Host          | What it does                                        |
| ------------- | --------------------------------------------------- |
| `add-plugins` | Previews one or more sources so users can add them. |
| `open-manga`  | Opens the details page for a manga.                 |
| `setup-sync`  | Prompts users to apply a sync configuration.        |

Open a link on a device with Mankai installed. In the app, tap **Scan QR Code** in **Settings** to scan a code, choose a QR image, or paste a link.

For links that take a Base62 URL, encode the UTF-8 bytes of the complete URL using the alphabet `0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz`.

## Add sources

Create an **Add to Mankai** link so users can preview and install your sources.

```text
mankai://add-plugins?<type>=<base62-url>&<type>=<base62-url>
```

Each query parameter names a source type and contains the Base62 encoding of that source's complete URL. A link can contain multiple parameters, including repeated types.

| Parameter  | Source            | URL to encode                                                                           | Optional URL query settings                              |
| ---------- | ----------------- | --------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| `js`       | JavaScript        | URL of the [JSON manifest](/api/javascript-plugins/)                                    | Configuration keys declared in the manifest              |
| `http`     | Mankai Compatible | Base URL of the [compatible API](/api/http-api/), where the server metadata is returned | `username` or `email`, and `password` (password sign-in) |
| `komga`    | Komga Server      | Server base URL                                                                         | `name`, `username`, `password`, `apiKey`, `authMode`     |
| `kavita`   | Kavita Server     | Server base URL                                                                         | `name`, `username`, `password`, `apiKey`, `authMode`     |
| `suwayomi` | Suwayomi Server   | Server base URL                                                                         | `name`, `username`, `password`, `authMode`               |

Use absolute HTTP or HTTPS URLs. File System sources and file shares such as SMB, FTP, SFTP, FTPS, NFS, WebDAV, and OPDS cannot be installed through this link.

### Source settings

Add optional settings to the source URL before encoding it. Keys such as `apiKey` and `authMode` are case-sensitive. For server sources, Mankai extracts the settings and removes the query, URL credentials, and fragment from the server endpoint. For JavaScript sources, Mankai fetches the complete manifest URL and applies query parameters that match its configuration keys.

For a Mankai Compatible source with [password sign-in](/api/http-api/#authentication-optional), use `username` by default or `email` when its metadata sets `useEmail: true`. For web sign-in, OAuth, and JavaScript plugin authentication, users sign in after installation from **Settings → Sources → [source] → Credentials**.

For Komga and Kavita, `authMode` accepts `password` or `api_key`. When omitted, Mankai selects `api_key` if the URL supplies a nonempty `apiKey`, and `password` otherwise.

:::note[Suwayomi authentication]

For Suwayomi, `authMode` accepts `none`, `basic_auth`, `simple_login`, or `ui_login` and defaults to `none`. For authenticated servers, set `authMode` to match the server's authentication mode.

:::

### Share a link

Use the complete import URL as an anchor's `href` or as the text of a QR code. In HTML, escape the ampersands that separate query parameters. Provide a text link alongside the QR code so users can open or paste it on the same device.

:::caution[Credentials in shared links]

Anyone who receives a link or QR code can read credentials included in it. For public links, leave out passwords and API keys and let users configure them in **Settings → Sources** after adding the source.

:::

### Preview and installation

Mankai loads each source using its specified type. JavaScript manifests and Mankai Compatible server metadata must be reachable for their previews to load. Successfully loaded sources are selected automatically. Users can deselect any they do not want, then tap **Add**.

Invalid entries are skipped. If no usable entries remain, Mankai reports an invalid link. An unsupported type or a source that cannot load appears as a failed preview and cannot be selected.

:::note[Duplicate source IDs]

If an installed source or another selected source has the same ID, Mankai asks the user to **Overwrite** or **Cancel**. Avoid including different configurations with the same source ID in a single link.

:::

## Open manga

```text
mankai://open-manga?<source-id>=<manga-id>
```

Use one query parameter. Its name is the source ID and its value is the manga ID from that source. Percent-encode characters as needed in both IDs.

Users can generate this link with **Share** on the manga details page. The recipient needs the same source ID on their device, and the source must support manga details.

## Set up sync

```text
mankai://setup-sync?<engine>=<base62-url>
```

Use one query parameter. Its name selects the sync engine and its value is the Base62 encoding of the complete HTTP or HTTPS URL, including any settings.

Mankai shows the sync engine and server URL for confirmation. Tap **Save Configuration**, or **Replace** if sync settings already exist. For server setup and sign-in steps, see [Sync across devices](/guides/sync/).

### Custom Server

Use `http` with your sync server URL. To sign the user in when they apply the link, include both `username` and `password` in the server URL query before encoding. You can also put both credentials in the server URL's user info. For links shared publicly, leave out credentials so users can sign in from **Settings → Sync**.

### Supabase

Use `supabase` with your project URL. Add the publishable key as the `key` query parameter before encoding. After applying the link, users choose a sign-in provider in **Settings → Sync**.
