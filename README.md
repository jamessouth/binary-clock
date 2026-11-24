<h1 align="center">binary-clock</h1>

<p>&nbsp;</p>

<p align="center">
	<a href="https://github.com/jamessouth/binary-clock/blob/master/LICENSE"><img src="https://img.shields.io/github/license/jamessouth/binary-clock"></a>
	<a href="https://archlinux.org/"><img src="https://img.shields.io/badge/Linux-d.svg?logoWidth=40&labelColor=d35e49&color=E3C567&logoColor=000000&logo=Linux"></a>
	<a href="https://fontforge.org/en-US/"><img src="https://img.shields.io/badge/made%20with-FontForge-%23529EE0.svg"></a>
	<img src="https://img.shields.io/badge/awesome-%C6%94%F0%9D%9A%BA%C5%9E-brightgreen.svg">
</p>

<p>&nbsp;</p>

## Description
This repo is a family of fonts that represent numbers in base 2 as columns of dots like on a [binary clock](https://en.wikipedia.org/wiki/Binary_clock). The only glyphs are 0-9. Other characters should fall back to the first font that contains them.

<p>&nbsp;</p>

## Appearance
|Font Table|Running Clock|
|:-:|:-:|
|<picture><source media="(prefers-color-scheme: dark)" srcset="montagedark.jpg"><img alt="table of fonts" src="montagelight.jpg"></picture>|<img alt="binary clock" src="vid.gif">|

<p>&nbsp;</p>

## Installation
To install a particular font:
```bash
sudo mkdir -pv /usr/share/fonts/BinaryClock && cd /usr/share/fonts/BinaryClock && sudo curl -JOL https://github.com/jamessouth/binary-clock/blob/master/BinaryClockLigatureMono.ttf?raw=true && sudo fc-cache -fv && fc-list | awk '/BinaryClock/ {print $2}'
```
This will create a directory for the Binary Clock font family in `/usr/share/fonts/`, change to it, download the font file, update your font cache, and output the name and style. Replace the filename as needed.

To install all of them:
```bash
curl -JOL https://github.com/jamessouth/binary-clock/blob/master/fonts.zip?raw=true && sudo mkdir -pv /usr/share/fonts/BinaryClock && sudo unzip fonts.zip -d /usr/share/fonts/BinaryClock && sudo fc-cache -fv && fc-list | awk '/BinaryClock/ {print $2}'
```
This will download the zip file with all 10 font files and the LICENSE, create the Binary Clock directory, unzip the files into it, update your font cache, and output the names and styles.

<p>&nbsp;</p>
