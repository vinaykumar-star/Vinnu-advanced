# Vinnu

![Vinnu logo](assets/icon.png)

**Vinnu** is a desktop assistant for macOS, Windows and Linux. Talk or type to control supported desktop tasks, use your preferred AI provider, or run supported features locally.

**Developed by CHILUVERU VINAY KUMAR**

[![Build and test](https://github.com/vinaykumar-star/Vinnu-advanced/actions/workflows/ci.yml/badge.svg)](https://github.com/vinaykumar-star/Vinnu-advanced/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/vinaykumar-star/Vinnu-advanced?display_name=tag)](https://github.com/vinaykumar-star/Vinnu-advanced/releases/latest)

## Download

Visit [the latest Vinnu release](https://github.com/vinaykumar-star/Vinnu-advanced/releases/latest) for current installers and archives. Release links update automatically when a new version is published.

## Features

- Voice and text control for supported desktop tasks.
- Connect to supported hosted AI providers or a local model server.
- Built-in commands for common actions.
- Desktop builds for macOS, Windows and Linux.

See the [product guide](PRODUCT.md), [security and privacy notes](SECURITY.md), and [contribution guide](CONTRIBUTING.md) for details.

## Build from source

Use Node.js 24 and npm. Local speech builds also need CMake and a C++ toolchain.

    git clone https://github.com/vinaykumar-star/Vinnu-advanced.git
    cd Vinnu-advanced
    node scripts/check-lockfile.js
    npm ci --ignore-scripts
    npm start

Add your own provider key in the app to use hosted AI features. The app does not include paid API access.

## License and attribution

Vinnu is developed by **CHILUVERU VINAY KUMAR**. This repository adapts [OpenSky](https://github.com/saadkamal/opensky), originally created by Saad Kamal and OpenSky contributors. The MIT copyright notices for both projects are preserved in [LICENSE](LICENSE).
