# Pull Request

## Summary

<!-- Briefly describe what this pull request changes and why. -->

## Type of Change

- [ ] Bug fix
- [ ] Feature / modeling improvement
- [ ] Visualization or report update
- [ ] Documentation update
- [ ] Dependency or security update
- [ ] CI / repository configuration

## Verification Checklist

- [ ] `ruff check .` passes with no errors
- [ ] `pyrefly check` passes with `0 errors`
- [ ] `python -m unittest discover -s tests -v` passes
- [ ] Notebook outputs and HTML/PDF reports are updated (if notebook changed)
- [ ] No secrets, `.local/` files, or untrusted `.pkl` files are staged
