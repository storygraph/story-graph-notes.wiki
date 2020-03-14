## Guidelines for teamwork
New convention. Use:
- 💡 for in progress
- ✅ for done
- ❌ for won't do

- [Refactoring guide](https://refactoring.guru/?fbclid=IwAR33p7i42NAOiGz3cEQ0amcMThmmjPtu1JqdnMWvscfnZWZqgP3UbuAb7dM)
- [Go code review guide](https://refactoring.guru/?fbclid=IwAR33p7i42NAOiGz3cEQ0amcMThmmjPtu1JqdnMWvscfnZWZqgP3UbuAb7dM)
- Use **gofmt**, **golint**, **shellcheck**
- Use LiveShare extension of VS Code for Remote Pairing
- [DOCUMENTATION] Use notes for shared docs. Embrace the use of Github wikis, by adding a bullet list on the README.md of each repo to it's specific wiki pages
- Separate Repo for Concourse CI/CD
- Use [KinD](https://github.com/kubernetes-sigs/kind) for bootstrapping k8s in docker container in CI/CD
- Run regression tests before merging PRs
- Enforce gofmt and golint as Github actions
- Embrace TDD (BDD?) with high test coverage (>= 90%)