# Numpy

Hands-on Jupyter notebooks covering NumPy fundamentals, array operations, and real-world data analysis examples.

## Contents

| Notebook | Topics Covered |
| --- | --- |
| [phase-1.ipynb](phase-1.ipynb) | Creating 1D/2D arrays from lists, Python list vs NumPy performance comparison, creating arrays from scratch (`zeros`, `ones`, `full`, `random`, `arange`), vectors/matrices/tensors, array properties (`shape`, `ndim`, `size`), and reshaping (`reshape`, `flatten`, `ravel`, `.T`). |
| [phase-2.ipynb](phase-2.ipynb) | 1D & 2D slicing, sorting (`np.sort` along axes), boolean filtering and masking, fancy indexing vs `np.where()`, shape compatibility checks, stacking (`np.vstack`, `np.hstack`), and deleting elements (`np.delete`). |
| [phase3_.ipynb](phase3_.ipynb) | Business sales analysis (Zomato restaurant sales, 2021–2024) using `np.sum`, `np.min`, `np.max`, `np.mean`, and `np.cumsum`, plotting average cumulative sales with Matplotlib, and vector math (addition, subtraction, element-wise multiplication, dot product, and angle between vectors). |

## Setup & Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/YashRajNegi/Numpy.git
   cd Numpy
   ```

2. Create and activate a virtual environment (optional):
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS / Linux
   source venv/bin/activate
   ```

3. Install dependencies:
   ```bash
   pip install numpy matplotlib jupyter
   ```

4. Open the notebooks in Jupyter or VS Code and run the cells:
   ```bash
   jupyter notebook
   ```
