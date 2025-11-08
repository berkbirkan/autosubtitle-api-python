# PyPI'ye Yayınlama Talimatları

## Paket Başarıyla Build Edildi ✅

Paket dosyaları `dist/` klasöründe hazır:
- `autosubtitle_api-1.0.0.tar.gz`
- `autosubtitle_api-1.0.0-py3-none-any.whl`

**Not:** PyPI'de paket adı `autosubtitle-api` olarak görünecek, ancak Python'da import ederken `from autosubtitle import AutoSubtitleClient` şeklinde kullanılır.

## PyPI'ye Yayınlama

### 1. PyPI API Token Oluştur

1. https://pypi.org/account/login/ adresine gidin
2. Account Settings > API tokens bölümüne gidin
3. "Add API token" butonuna tıklayın
4. Token scope: "Entire account" veya sadece bu proje için
5. Token'ı kopyalayın (sadece bir kez gösterilir!)

### 2. Yayınlama

#### Yöntem 1: Token ile (Önerilen)

```bash
cd autosubtitle-python
python3 -m twine upload dist/*
```

Token istendiğinde:
- Username: `__token__`
- Password: PyPI token'ınız (örn: `pypi-AgEIcHlwaS5vcmcC...`)

#### Yöntem 2: Environment Variable ile

```bash
export TWINE_USERNAME=__token__
export TWINE_PASSWORD=pypi-AgEIcHlwaS5vcmcC...
python3 -m twine upload dist/*
```

#### Yöntem 3: .pypirc Dosyası ile

`~/.pypirc` dosyası oluşturun:

```ini
[pypi]
username = __token__
password = pypi-AgEIcHlwaS5vcmcC...
```

Sonra:

```bash
python3 -m twine upload dist/*
```

## Test PyPI (İsteğe Bağlı)

Önce test PyPI'ye yükleyip test edebilirsiniz:

```bash
python3 -m twine upload --repository testpypi dist/*
```

Test PyPI'den yükleme:

```bash
pip install --index-url https://test.pypi.org/simple/ autosubtitle-api
```

## Yayınlama Sonrası

Yayınlama başarılı olduktan sonra:

```bash
pip install autosubtitle-api
```

Paket şu adreste görünecek:
https://pypi.org/project/autosubtitle-api/

## Versiyon Güncelleme

Yeni versiyon yayınlamak için:

1. `pyproject.toml` dosyasında `version` değerini güncelleyin
2. Tekrar build edin: `python3 -m build`
3. Yayınlayın: `python3 -m twine upload dist/*`

