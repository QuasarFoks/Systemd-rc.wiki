# Зависимости
- ``clang`` или ``gcc``    Компилятор C/C++
- ``autoconf``             Генерация скриптов конфигурации
- ``automake``             Генерация Makefile.in
- ``make``                 Утилита сборки
- ``elogind``              (Опционально) менаджер управления сессиями 
# Сборка 
1. Клонируйте репозиторий и подготовьте среду сборки:
```
git clone https://github.com/QuasarFoks/Systemd-rc.git
cd Systemd-rc
autoreconf -fi
```
2. Создайте директорию для сборки и настройте проект:
```
mkdir -v build
cd       build

../configure \
    --prefix=/usr \
    --with-init=<ВАШ_INIT>
```
> Важно: Замените <ВАШ_INIT> на название вашего init-менеджера (например, openrc, runit, s6, dinit, bsd).
3. Скомпилируйте и установите:
```
make
sudo make install
```