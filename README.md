# BlockKids

A 2024 hackathon prototype for practicing arithmetic. A React interface presents an exercise and awards a virtual coin for a correct answer. A Rust program written with Sails models lesson progress for individual accounts on the Vara test network.

## Follow one answer through the code

1. The [React component](source-excerpts/frontend/src/components/TrafficLightComponents/Block_kids/Block_kids.tsx) reads the input, displays feedback and prepares a call to `MathLesson/SubmitAnswer`.
2. The [lesson service](source-excerpts/contract/app/src/services/math_lesson_service.rs) checks the submitted integer and returns a correct or incorrect event.
3. The [state module](source-excerpts/contract/app/src/states/math_lesson_state.rs) holds three exercises and a per-account progress map.

## Prototype limitations

The original screen checks for a fixed answer of 4. The Rust progress update works on a clone and the increment is commented out, so completing all three exercises is not demonstrated. The client also reads React state immediately after an update, which can submit the previous input. The original test-network deployment and end-to-end integration have not been verified.

## Source and local review

The [source excerpts](source-excerpts) reproduce selected files from the archives for browsing. They are incomplete as a standalone build. Use the full archives for local development.

| Original archive | Contents |
| --- | --- |
| [Frontend](traffic_light_frontend.zip) | React, TypeScript, Vite, Chakra UI and Gear hooks |
| [Contract](traffic_light_contract.zip) | Cargo workspace, Rust lesson service, Sails 0.6.1 and WASM build files |

Extract both archives into an empty folder. From the extracted frontend directory, review the manifest, install dependencies with Yarn and run `yarn dev`. For the contract, review the workspace manifests and run `cargo check --workspace` with a compatible Rust/WASM toolchain. These are development entry points, not verified build results.

The frontend references a test network. Inspect the program ID and interface before testing any integration. Reading the source requires no wallet.
