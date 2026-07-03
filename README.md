# Dockerized QR Code Generator

A Python program that generates a QR code PNG for a given URL, packaged in a
secure Docker image. The QR code links to a URL passed on the command line,
and the image runs as a non-root user.

## Run with Docker

Build the image:

    docker build -t qr-code-generator-app .

Run it, mapping a local folder so the QR code lands on your machine:

    docker run --rm -v "$PWD/qr_codes:/app/qr_codes" qr-code-generator-app --url https://github.com/Chima765432

The PNG is saved into the qr_codes folder with a timestamped name.

## Configuration

Environment variables, all optional:

- QR_CODE_DIR: folder for the QR codes, default qr_codes.
- FILL_COLOR: QR color, default red.
- BACK_COLOR: background color, default white.

Pass them with -e, for example:

    docker run --rm -e FILL_COLOR=blue -v "$PWD/qr_codes:/app/qr_codes" qr-code-generator-app --url https://www.njit.edu

## Security notes

The Dockerfile uses a slim base image, creates a non-root user named myuser,
gives it ownership of the output folders, and switches to it before the
program runs.

## Continuous integration

GitHub Actions builds the Docker image on every push to main, so a broken
Dockerfile fails the build.
