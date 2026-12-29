# Myanmar Handwriting Dataset

168 images of handwritten Myanmar (Burmese) text from 42 native writers. The dataset accompanies a paper accepted at ICAIIC 2027:

> Akari Kyaw Thein and Tuul Triyason, "Can Vision-Language Models Read Myanmar Handwriting? A Zero-Shot Benchmark on a Low-Resource Script"

## Contents

All files are in `images/` and are named `W<writer>_T<task>`, for example `W07_T3.jpeg`. Each writer contributed one image per task.

| Task | Content | Images |
|---|---|---|
| T1 | Words and short phrases | 42 |
| T2 | Sentences, 1 to 2 lines | 42 |
| T3 | Passages | 42 |
| T4 | Numbers: dates, addresses, short notes | 42 |

Most samples were written with a pen on plain paper and photographed with a smartphone. Some were written on a tablet. The files are JPEG and PNG, and a few JPEG files use the EXIF orientation flag, so apply it when you load them.

## Consent and privacy

All writers gave informed consent for their handwriting to be collected and publicly released for research use. Writers are identified only by an arbitrary number. The addresses in T4 come from an existing list and are not the writers' own.

Before release we made these changes:

- **All images:** location, device, and other embedded metadata were removed. This did not change the pixels.
- **W14_T4:** a phone number is covered with a solid box.
- **W08_T1 to W08_T4:** the paper background was replaced, because print from the back of the sheet showed through. The handwriting was kept.

The experiments in the paper used the images before these changes, so results on these five images may differ slightly from the paper.

If you are a writer and want your samples removed, please open an issue or contact the authors.

## Ground truth and scripts

Ground truth transcriptions and evaluation scripts are available from the authors upon reasonable request.

## Citation

Please cite the ICAIIC 2027 paper above if you use this dataset. Full citation details will be added after publication.

## Contact

Akari Kyaw Thein and Tuul Triyason (tuul.tri@sit.kmutt.ac.th), School of Information Technology, King Mongkut's University of Technology Thonburi, Bangkok, Thailand
