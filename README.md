# AIGC Design Toolkit

面向设计学生、视觉传达创作者与设计竞赛参与者的轻量级开源网页工具箱。
A lightweight, local-first toolkit for design students and competition board preparation.

## v0.1.0

- A0–A4 and custom print size / DPI calculator
- Local image resolution and effective PPI inspection
- Analogous, complementary and monochromatic HEX palettes
- Board grid planning with margins and gutters
- Editable, template-based design prompt generator (no AI API)

## Getting started / 使用方法

Download `index.html` and open it in a modern browser. No build step, dependencies or account required. Images are processed locally in your browser. Clipboard access may depend on browser permissions and hosting context.

## Limitations / 当前限制

The grid is a schematic, not an editable layout exporter. Print PPI is estimated from image dimensions and target paper size; cropping and bleed are not modeled. The prompt tool uses templates, not a language model.

## Roadmap / 后续计划

- Export palette and grid settings
- Add bleed and crop-aware print calculations
- Improve accessibility and multilingual UI
- Add automated tests

## Contributions / 贡献

Issues and pull requests are welcome. Please describe reproducible problems and avoid uploading private or unlicensed assets.

## License

MIT — see [LICENSE](LICENSE).
