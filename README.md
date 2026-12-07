# Family Roadmap

A private family page. The page in `index.html` is encrypted and opens only with the family password.

## How to open it

1. Open `index.html` in this repository and download the file.
2. Open the downloaded file in a current browser (Chrome, Safari, Edge or Firefox).
3. Enter the family password and select **Open the roadmap**.

The password is not stored in this repository. Ask John for it.

## How it is protected

- The page content is encrypted with AES-256-GCM.
- The key is derived from the password with PBKDF2-SHA256 (600,000 iterations).
- Unlocking happens in your browser. The password is never sent anywhere.
- This repository is public, so the page is only as safe as the password is hard to guess.

## Updating the page

The readable version of the page is kept outside this repository. To publish a change, encrypt the new version with the family password and replace `index.html`.
