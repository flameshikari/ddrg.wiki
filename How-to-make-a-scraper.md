## How to Make a Scraper

Create a folder in **[distros](../tree/master/src/distros)** with next structure:

```
distro_name
├── info.toml
├── logo.png
└── scraper.py
```

If **distro_name** starts with underscore (e.g. **_disabled**), it will not be counted.

Let's take a look for every file.

### `info.toml`

**info.toml** contains a distro name and a link to the official website. Arch Linux **[info.toml](../tree/master/src/distros/arch/info.toml)** example:

```toml
name = "Arch Linux" # name of distro
url  = "https://example.com" # official site
```

If **info.toml** is missing or values ain't provided, fallback values will be used. Arch Linux fallback values will be next:

```toml
name = "arch" # distro folder name as value, also used in url
url  = "https://distrowatch.com/table.php?distribution=arch"
```

### `logo.png`

Should be 128x128px with transparent background. Arch Linux **[logo.png](../raw/master/src/distros/arch/logo.png)** example:

<br><p align="center">
  <img src="../raw/master/src/distros/arch/logo.png" alt="Arch Linux"/>
</p><br>

If **logo.png** is missing, the **[fallback logo](../raw/master/src/distros/drivedroid/logo.png)** will be used:

<br><p align="center">
  <img src="../raw/master/src/distros/drivedroid/logo.png" alt="DriveDroid Logo"/>
</p><br>

### `scraper.py`

A scraper can be written as you like, as long as it returns the desired values.

It must return an array of tuples (every tuple contains **iso_url**, **iso_arch**, **iso_size**, **iso_version** in order).

Arch Linux scraper returns next values:

```python
[
  (
    'https://mirror.yandex.ru/archlinux/iso/2021.05.01/archlinux-2021.05.01-x86_64.iso',
    'x86_64',
    792014848,
    '2021.05.01'
  ),
  (
    'https://mirror.yandex.ru/archlinux/iso/2021.06.01/archlinux-2021.06.01-x86_64.iso',
    'x86_64',
    811937792,
    '2021.06.01'
  ),
  (
    'https://mirror.yandex.ru/archlinux/iso/2021.07.01/archlinux-2021.07.01-x86_64.iso',
    'x86_64',
    817180672,
    '2021.07.01'
  ),
  (
    'https://mirror.yandex.ru/archlinux/iso/archboot/2020.07/archlinux-2020.07-1-archboot-network.iso',
    'x86_64',
    516947968,
    '2020.07'
  ),
  (
    'https://mirror.yandex.ru/archlinux/iso/archboot/2020.07/archlinux-2020.07-1-archboot.iso',
    'x86_64',
    1280491520,
    '2020.07'
  )
]
```

A scraper includes `from public import *` in top which imports next stuff to the namespace:

- **bs** (short for **BeautifulSoup**)
- **json**
- **re**
- **requests**

Also it includes these functions:

- **get_afh_url(iso_url)** — returns a download link for the file from AndroidFileHost<br>
**iso_url** must be like this: https://androidfilehost.com/?fid=8889791610682936459
- **get_iso_arch(iso_url)** — returns the used processor architecture of **iso_url**
- **get_iso_size(iso_url)** — returns the file size of **iso_url** in bytes

Arch Linux **[scraper.py](../raw/master/src/distros/arch/scraper.py)** example:

```python
from public import *  # noqa


def init():

    array = []
    base_urls = [
        "https://mirror.yandex.ru/archlinux/iso/latest",
        "https://mirror.yandex.ru/archlinux/iso/archboot/latest"
    ]

    for base_url in base_urls:

        html = bs(requests.get(base_url).text, "html.parser")

        for filename in html.find_all("a", {"href": re.compile("^.*\.iso$")}):

            iso_url = f"{base_url}/{filename['href']}"
            iso_arch = get_iso_arch(iso_url)
            iso_size = get_iso_size(iso_url)
            iso_version = re.search(r"-(\d+.\d+(.\d+)?)", iso_url).group(1)

            array.append((iso_url, iso_arch, iso_size, iso_version))

    return array
```