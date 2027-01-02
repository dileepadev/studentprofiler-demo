# Changelog

All notable changes to this project are documented in this file.

Changes are organized into the following categories:

- **Added:** New features or functionality introduced to the project.
- **Changed:** Modifications to existing functionality that do not add new features.
- **Fixed:** Bug fixes that resolve issues or correct unintended behavior.
- **Removed:** Features or components that have been removed from the project.

## [Unreleased]

- Changes for the next release are available in development branches.

## [v0.1.1] - 2027-01-02

Security updates for the web app's Python packages. The app gives the same results as before.

### Changed - v0.1.1

- Update Keras to 3.16.0, Flask to 3.1.3, Werkzeug to 3.1.9, OpenCV to 4.14.0.94 and scikit-learn to 1.9.1, with matching versions of NumPy, pandas, Matplotlib and joblib. The old versions had 24 known security advisories.
- The web app now needs Python 3.11 or newer.

### Fixed - v0.1.1

- The web app loads its saved emotion model with Keras 3.
- The checklist links in the pull request template open from a pull request.

## [v0.1.0] - 2026-12-31

### Added - v0.1.0

- First tagged release of Student Profiler Demo on GitHub. The project was first released on September 1, 2023.
- Web app and Flutter mobile app for student profiling with the VARK learning model.
- Sample detectors for behavior patterns, facial emotions and sentiment. Datasets and trained models are not included.

### Changed - v0.1.0

- Clean re-upload to new GitHub account for migration purposes.

### Fixed - v0.1.0

- Minor compatibility fixes to ensure the project runs correctly in the current environment.

<!-- e.g., -->
<!-- Unreleased -->
<!-- v2.0.0 -->
<!-- v1.1.0 -->
<!-- v0.1.1 -->
<!-- v1.0.0 -->
<!-- v0.0.1 -->

[Unreleased]: https://github.com/dileepadev/studentprofiler-demo/branches
[v0.1.1]: https://github.com/dileepadev/studentprofiler-demo/releases/tag/v0.1.1
[v0.1.0]: https://github.com/dileepadev/studentprofiler-demo/releases/tag/v0.1.0
