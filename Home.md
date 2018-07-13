Example of replacing devstack/edx-platform for our own, using branch `open-pre-release/hawthorn.azure`:

```bash
cd edx-platform
git remote set-url origin git@github.com:eduNEXT/edx-platform.git
git remote -v
git fetch origin open-pre-release/hawthorn.azure
git checkout open-pre-release/hawthorn.azure
git clean -f -x -d
paver install_prereqs
make lms-shell
paver install_prereqs
exit
make studio-shell
paver install_prereqs
exit
make lms-static
make studio-static
```