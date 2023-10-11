### Build and optimize WASM runtime

Use [srtool cli](https://github.com/chevdor/srtool-cli) to compile WASM runtime:

	$> srtool build -r runtime/ --package da-runtime

WASM runtime is already optimized by `srtool` with `wasm-opt` from [Binaryen](https://github.com/WebAssembly/binaryen). If needed, WASM runtime can be further optimized by using:

	$> wasm-opt -Oz -o ./da_runtime.compact.wasm \
		./runtime/target/srtool/release/wbuild/da-runtime/da_runtime.compact.wasm