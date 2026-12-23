# Restricted Hartree–Fock (RHF) SCF from Scratch in Python

A from-scratch implementation of the closed-shell **restricted Hartree–Fock
self-consistent field (SCF)** method, written with NumPy. Psi4 is used only to
generate the atomic-orbital integrals and to validate the final energy.

The project's goal is to bridge the gap between the theory of the
Hartree–Fock method and the actual mathematical steps needed to compute the
HF energy. Every step of the SCF procedure is written out explicitly, so the
code maps directly from the equations in Szabo & Ostlund to working code. It
also serves as a foundation for more advanced electronic-structure methods.

## Results

| Molecule | Basis | Basis functions | Occupied orbitals | SCF iterations | RHF energy (Eₕ) | Matches Psi4 (10⁻⁶) |
|---|---|---|---|---|---|---|
| H₂O | STO-3G | 7 | 5 | 13 | −74.94207990 | ✅ |
| CH₄ | STO-3G | 9 | 5 | 8 | −39.72685032 | ✅ |

---

## 1. Background: the Hartree–Fock method

The Hartree–Fock (HF) method, also called the **self-consistent field (SCF)**
method, is an approximate way to solve the electronic Schrödinger equation.
That equation comes from applying the Born–Oppenheimer approximation to the
time-independent Schrödinger equation. HF describes the electrons with
one-electron wavefunctions, called **orbitals**.

The key approximation is that each electron moves independently in the
*average* field of all the other electrons, instead of responding to their
instantaneous positions. The many-electron problem therefore reduces to a set
of coupled one-electron problems. As a result, the HF energy does not include
**electron correlation**, and it is exact only for one-electron systems such as
the hydrogen atom. Even so, HF is the standard starting point for more
accurate correlated methods such as MP2 and coupled cluster.

The method is iterative, which is where "self-consistent" comes from:

1. Start from an approximate Hamiltonian (an initial guess for the orbitals).
2. Solve the one-electron equations to obtain an improved set of orbitals.
3. Rebuild the effective Hamiltonian from those orbitals and solve again.
4. Repeat until the energy and orbitals stop changing.

HF is also the basis of **molecular-orbital (MO) theory**. In MO theory each
electron's motion is described by a single-particle function, an orbital,
that does not depend explicitly on the instantaneous motions of the other
electrons.

## 2. Computational methodology

- **Python and Jupyter Notebook:** chosen because Python is high-level and
  well suited to mathematical and scientific work.
- **NumPy:** used for all matrix operations, including products,
  eigen-decompositions and transformations.
- **Psi4:** its Python API computes the one- and two-electron integrals for
  any molecule. It is also used to compute a reference HF energy for
  validation.
- **Settings:** STO-3G basis, `scf_type = direct`, and an energy convergence
  of 10⁻⁸ Eₕ.

## 3. Algorithm walkthrough

The notebook follows these steps, using water as the sample molecule.

### Step 1: Integrals and system information
The molecular geometry (as a Z-matrix) and options are passed to Psi4. Psi4's
`MintsHelper` then computes these matrices, which are stored as NumPy arrays:

- the overlap matrix **S**
- the kinetic-energy matrix **T**
- the nuclear-attraction (potential-energy) matrix **V**
- the two-electron repulsion integrals (μν|λσ)

The code also prints the number of basis functions and the number of doubly
occupied orbitals, both of which are needed later.

### Step 2: Core Hamiltonian
**H**_core = **T** + **V**

### Step 3: Orthogonalizing matrix S⁻¹ᐟ²
`np.linalg.eigh` diagonalizes **S**, giving eigenvalues **s** and eigenvectors
**U**. The inverse square root of each eigenvalue forms a diagonal matrix,
which is transformed back to the original basis (symmetric orthogonalization):

**S**⁻¹ᐟ² = **U** diag(**s**⁻¹ᐟ²) **U**ᵀ

### Step 4: Initial guess from the core Hamiltonian
The core Hamiltonian is transformed into the orthogonal basis and
diagonalized:

**F**′ = (**S**⁻¹ᐟ²)ᵀ **H**_core **S**⁻¹ᐟ²,  **F**′**C**′ = **C**′**ε**

The code checks that the eigenvalues come out in ascending order, so that the
lowest-energy orbitals are the ones occupied.

### Step 5: Initial density matrix
The eigenvectors are transformed back to the original AO basis,
**C** = **S**⁻¹ᐟ² **C**′. Only the columns for the occupied orbitals are kept,
and they form the initial density matrix:

**D** = **C**_occ **C**_occᵀ

### Step 6: SCF iterations
The loop starts by setting the convergence thresholds (ΔE < 10⁻⁸ Eₕ, density
change < 10⁻³, at most 25 iterations) and taking the nuclear repulsion energy
E_nuc from Psi4. Then, in each iteration:

1. Build the Coulomb and exchange matrices from the density and the
   two-electron integrals:
   J_μν = Σ_λσ D_λσ (μν|λσ),  K_μν = Σ_λσ D_λσ (μλ|νσ)
2. Form the Fock matrix: **F** = **H**_core + 2**J** − **K**
3. Compute the SCF energy:
   E = Σ_μν D_μν (H_μν + F_μν) + E_nuc
4. Compute the change in energy from the previous iteration and the change in
   the density matrix (the root of the summed squared differences).
5. If both changes are below their thresholds, stop. Otherwise, transform
   **F** to the orthogonal basis, diagonalize it, back-transform the
   coefficients, build a new density matrix and repeat.

If the maximum number of iterations is reached without converging, the code
raises an exception.

### Step 7: Validation against Psi4
The converged energy is compared with `psi4.energy('SCF')` using
`psi4.compare_values`. This prints PASSED (and returns `True`) when the two
agree to the requested number of decimal places (6 here).

## 4. Test runs

### Water (H₂O)
- **Geometry:** O–H = 1.1 Å, H–O–H = 104°
- **Size:** 7 basis functions, 5 occupied orbitals
- **Result:** converges to **−74.94207990 Eₕ** in 13 iterations and matches
  Psi4 (PASSED)

### Methane (CH₄)
- **Geometry:** C–H = 1.085 Å, tetrahedral (109.4712°)
- **Size:** 9 basis functions, 5 occupied orbitals
- **Result:** converges to **−39.72685032 Eₕ** in 8 iterations and matches
  Psi4 (PASSED)

To run methane, comment out the water geometry in the notebook's second cell
and uncomment the methane block.

## 5. Conclusion

The self-written code computes the restricted Hartree–Fock energies of neutral
water and methane, and both agree with Psi4 to within 10⁻⁶ Eₕ.

---

## Repository contents

| File | Description |
|---|---|
| `Hartree_Fock_Algorithm.ipynb` | Notebook with the step-by-step implementation and outputs |

## Requirements

- Python 3.8+ (tested with Python 3.11, Psi4 1.11 and NumPy 2.4)
- NumPy
- [Psi4](https://psicode.org), installed from conda-forge. It is not on PyPI,
  so `pip install psi4` will not work.
- Jupyter

```bash
conda create -n hf -c conda-forge python=3.11 psi4 numpy jupyter
conda activate hf
jupyter notebook Hartree_Fock_Algorithm.ipynb   # then Run All
```

The notebook needs no input files: the geometry is defined in the second cell.

## Usage

Edit the geometry block in the second cell to run another closed-shell
molecule:

```python
mol = psi4.geometry("""
O
H 1 1.1
H 1 1.1 2 104
symmetry c1
""")
psi4.set_options({'basis': 'sto-3g', 'scf_type': 'direct', 'e_convergence': 1e-8})
```

## Limitations and possible extensions

- Closed-shell (RHF) only; no UHF/ROHF.
- No DIIS acceleration, so convergence relies on plain fixed-point iteration.
- J and K are built with explicit Python loops for clarity. That scales as
  O(N⁴) in pure Python; `np.einsum` would make it much faster.
- Natural next steps: DIIS, MP2 or CCSD on top of the converged orbitals, and
  UHF for open-shell systems.

## References

- A. Szabo and N. S. Ostlund, *Modern Quantum Chemistry: Introduction to
  Advanced Electronic Structure Theory*
- C. D. Sherrill, [Hartree–Fock programming project](http://vergil.chemistry.gatech.edu/resources/programming/hf-project.pdf)
  and [Introduction to Hartree–Fock theory](http://vergil.chemistry.gatech.edu/notes/hf-intro/hf-intro.pdf),
  Georgia Tech
- [Psi4 manual](https://psicode.org/psi4manual/master/index.html)

## Context

Developed as the course project for Computational Chemistry (CHEM 6485),
Georgia Institute of Technology.
