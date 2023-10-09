## Automated Testing Guide for pySafeVault

Welcome to the `pySafeVault` Automated Testing Guide.

Ensuring the reliability and security of our tool is paramount, and automated tests play a pivotal role in this.

This page offers a brief overview and instructions on how to run and understand the automated tests for `pySafeVault`.

---

## Overview:

Automated tests provide a way to ensure that existing features remain intact (regression testing) and that new features work as intended. 

In the context of `pySafeVault`, these tests verify encryption, decryption, and the zipping functionalities, among others.

---

## Running the Tests:

**1. Navigate to the root directory of the `pySafeVault` project:**

```bash
cd path_to_your_directory/pySafeVault
```

**2. Install pytest (if not already installed):**

```bash
pip install pytest
```

**3. Execute the Tests:**

```bash
pytest
```

Upon running this command, `pytest` will automatically detect and execute all tests in the project, and you'll see a summary of passed and failed tests.

---

## Test Structure:
- `test_decryptor.py:` Contains tests verifying the decryption functionality.
- `test_encryptor.py:` Contains tests checking the encryption mechanism.
- `test_zipper.py:` Ensures that the zipping and unzipping processes work as intended.

---

## Contributing and Adding Tests:

If you are contributing to `pySafeVault` or adding new features, ensure:

- Each new feature or modification is accompanied by corresponding tests.

- Before submitting a pull request or merging changes, run all tests to ensure no regressions have been introduced.

---

## Final Thoughts:

Regularly running and updating automated tests ensures the continuous reliability of `pySafeVault`.

As the tool evolves, the test suite will expand, providing an ever-growing safety net against potential issues.
