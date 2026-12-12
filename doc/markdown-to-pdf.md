# markdown to pdf

## install

```
apt install pandoc
curl -fsSL https://install.typst.community/install.sh | sh
```

## usage

```sh
pandoc test.md --pdf-engine=typst -V mainfont="DejaVu Serif" -o out.pdf
```
