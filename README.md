# 🧬 DNA Sequence Analyzer

A lightweight Python script for analyzing DNA sequences — calculate GC content, count nucleotide bases, convert DNA to RNA, and generate the reverse complement, all from a single input string.

![Python](https://img.shields.io/badge/Python-3.7%2B-3776AB?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Active-success)

---

## 📖 Overview

This tool takes a raw DNA sequence as input and performs core bioinformatics operations commonly used when working with genetic data — useful for students, hobbyists, or anyone exploring computational biology basics.

## ✨ Features

- ✅ **Sequence validation** — checks that the input contains only valid nucleotide bases (`A`, `T`, `G`, `C`)
- 📊 **GC content calculation** — computes the percentage of G and C bases in the sequence
- 🔢 **Nucleotide counting** — tallies occurrences of each base (A, T, G, C)
- 🔄 **DNA → RNA conversion** — transcribes the DNA sequence into its RNA equivalent
- 🧩 **Reverse complement** — generates the reverse complement strand

## 🛠️ Requirements

- Python 3.7 or higher
- No external dependencies — uses only the Python standard library

## 🚀 Getting Started

### Installation

```bash
git clone https://github.com/Akashraju245/dna_analyzer.py.git
cd dna_analyzer.py
```

### Usage

Run the script and follow the prompt to enter a DNA sequence:

```bash
python dna_analyze.py
```

### Example

**Input:**
```
ATGCGTAACG
```

**Output:**
```
Sequence Length     : 10
GC Content          : 50.0%
Base Count           A: 3  T: 2  G: 3  C: 2
RNA Sequence        : AUGCGUAACG
Reverse Complement  : CGTTACGCAT
```

> Output format may vary slightly depending on the script version — run it locally to see exact results.

## 📁 Project Structure

```
dna_analyzer.py/
├── dna_analyze.py     # Main script — core analysis logic
└── README.md          # Project documentation
```

## 🗺️ Roadmap

- [ ] Accept input from FASTA files
- [ ] Add command-line arguments (argparse) instead of interactive prompts
- [ ] Export results to CSV/JSON
- [ ] Add unit tests
- [ ] Support batch processing of multiple sequences

## 🤝 Contributing

Contributions are welcome! If you'd like to improve this project:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

## 📄 License

This project is open source. Consider adding a [LICENSE](LICENSE) 

## 👤 Author

**Akashraju245**
GitHub: [@Akashraju245](https://github.com/Akashraju245)

---

⭐ If you found this project useful, consider giving it a star on GitHub!
