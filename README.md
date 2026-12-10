# FieldScout: From Drone Image to Field Action

FieldScout is an offline AI scouting assistant for soybean fields. A fine-tuned YOLO26n-cls model labels each drone tile as healthy, rust, mosaic or pest damage directly in the browser (onnxruntime-web, no server). Fixed rules turn the labels into zone alerts with steps and a source.

**Live app:** https://felixsiebenlist.github.io/fieldscout_application/

Final Individual Project, AI Application for Digital Transformation 2026 (Prof. Mingu Lee), Technology Management, Economics and Policy Program (TEMEP), Seoul National University. Felix Siebenlist, 2026-82171.

## How the demo works

- The field is a simulated 5 by 10 grid. Each cell is one real drone frame, cut into 6 tiles.
- Every flight places the 50 frames on new positions; each class forms one or two connected patches.
- A tile below 0.90 certainty is marked "unsure". A zone alert is raised when at least 3 of 6 tiles show the same problem.
- Advice comes from extension sources (UNL CropWatch, NC State Extension, NCIPM 2014), not from a language model.

## Limits

Zone positions are simulated because the source images carry no GPS. Labels come from experts by eye, not from a lab. The app has not been tested on a real tablet or in the field.

## Files

| File | Content |
|---|---|
| `index.html` | The app |
| `demo.json` | Frame list, class names, thresholds and recorded results (fallback if the model cannot load) |
| `model.json` | The fine-tuned YOLO26n-cls model (ONNX, base64) |
| `ort.wasm.min.js`, `ort-wasm-simd-threaded.*` | ONNX Runtime Web |
| `frames/` | 50 drone frames |

## Sources and licences

- Images: Shinde, S. and Attar, V. (2024) MH-SoyaHealthVision, Mendeley Data V1, doi:10.17632/hkbgh5s3b7.1, CC BY 4.0. Frames were cut into tiles and resized.
- Model: Ultralytics YOLO26 (Jocher et al., 2026), AGPL-3.0. The fine-tuned model in this repository is therefore shared under AGPL-3.0.
- Runtime: ONNX Runtime Web (Microsoft), MIT License.
