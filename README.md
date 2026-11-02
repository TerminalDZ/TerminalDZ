# Idriss Boukmouche

Backend / full-stack engineer, Algeria. I built production systems in payments and eSIM distribution with the team I led, I lead engineering on a B2B travel booking platform, and I spend the rest of my time on GSM modems, Laravel packages and the occasional simulator. Open to relocation and remote work.

Day to day: NestJS, Laravel, TypeScript, Vue, gRPC, PostgreSQL, MongoDB, Docker. FastAPI when the job is Python.

## Work

**Payments.** A payment gateway, mobile and internet top-ups, and a bill payment API for Algerian utilities and telecom operators. Bill payment here is asynchronous whether you like it or not, since the systems it depends on settle on their own schedule, so the API and its SDKs were built around acknowledgements, polling and receipts rather than pretending a request can succeed synchronously. The rest is mostly an exercise in idempotency: one settlement event, one account, once, no matter how many times a callback fires.

**eSIM.** A management and distribution platform for eSIM profiles. The work I'm proudest of there is unglamorous: replacing a webhook integration with a typed gRPC contract, splitting an 1,150-line service into units that can be tested on their own, and getting the suite past 500 tests before touching the refund path. That last step caught a refund edge case before it reached a customer.

**Travel.** A B2B booking platform for travel agencies. Hotel inventory comes from several suppliers whose APIs disagree on almost everything, so instead of an adapter per provider there's one `HotelClient` that tolerates the dialects and normalises at the edge. Laravel and Livewire, built around the payment rails that actually exist in Algeria (domestic cards, no international gateways).

## Open source

**Payments**

- [billpay-node-sdk](https://github.com/TerminalDZ/billpay-node-sdk). Node.js/TypeScript SDK for a bill payment API covering Algerian utilities and telecom operators. Zero runtime dependencies, ships CJS, ESM and types. The README spends most of its length on the one thing integrators get wrong: a `200` is an acknowledgement, not a result.
- [ocpay-python-sdk](https://github.com/TerminalDZ/ocpay-python-sdk), [ocpay-flutter-sdk](https://github.com/TerminalDZ/ocpay-flutter-sdk). SDKs for a payment gateway: create a payment link, check its status, handle the failure modes properly.

**Telecom and hardware**

- [SIM-Card-Management-System-DZ](https://github.com/TerminalDZ/SIM-Card-Management-System-DZ). Async FastAPI REST and WebSocket API that drives several Huawei USB modems at once for SMS, USSD and SIM info, with operator profiles for Ooredoo, Djezzy and Mobilis kept in editable JSON rather than in code. Docker with USB pass-through.
- [AT-Command-Emulator](https://github.com/TerminalDZ/AT-Command-Emulator). Simulates a GSM modem so modem code can be tested without hardware or a live SIM.
- [iba-serial](https://github.com/TerminalDZ/iba-serial). Cross-platform PHP serial port library tuned for AT commands (Windows COM, Linux ttyUSB, macOS cu).

**Laravel and PHP**

- [Laravel-Yalidine](https://github.com/TerminalDZ/Laravel-Yalidine). Laravel package for the Yalidine delivery API: parcels, tracking, wilaya and commune data, fee calculation, rate-limit handling. On Packagist as `terminaldz/laravel-yalidine`.
- [electron-php-mysql](https://github.com/TerminalDZ/electron-php-mysql). Bundles PHP and MySQL inside Electron for offline desktop installs of PHP apps.
- [WebToDesk](https://github.com/TerminalDZ/WebToDesk). Wraps a website into a native desktop app on Electron.

**Experiments**

- [contexto-solver](https://github.com/TerminalDZ/contexto-solver). Go CLI that plays contexto.me end to end with Playwright, hill-climbing over GloVe nearest neighbours. Built for fun, kept because the embedding search turned out to be a useful reference.
- [OSM-Pathfinder-Simulator](https://github.com/TerminalDZ/OSM-Pathfinder-Simulator), [PathWeaver-MPC-Simulator](https://github.com/TerminalDZ/PathWeaver-MPC-Simulator). Pathfinding on real OpenStreetMap data, and model predictive control of a car along a planned path, both in the browser.

## Teaching and community

I teach web development to adult learners and run programming, robotics and no-code workshops for young people across Algeria. I also lead the digitisation of a national scouting alumni organisation's management system, which started as [IntisarApp](https://github.com/TerminalDZ/IntisarApp) and grew from there.

## Contact

[terminaldz.github.io](https://terminaldz.github.io) · [LinkedIn](https://www.linkedin.com/in/idriss-boukmouche/) · boukemoucheidriss@gmail.com

CV: [English](https://terminaldz.github.io/cv/Idriss-Boukmouche-CV.pdf) · [Français](https://terminaldz.github.io/cv/Idriss-Boukmouche-CV-FR.pdf)
