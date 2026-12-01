---
icon: circle-chevron-right
---

# Как запустить Arcane

<figure><img src="../.gitbook/assets/image (172).png" alt=""><figcaption></figcaption></figure>

**МОЙ FUNPAY** - [https://funpay.com/users/4526933/](https://funpay.com/users/4526933/)

**МОЙ FUNPAY** - [https://funpay.com/users/4526933/](https://funpay.com/users/4526933/)

**МОЙ FUNPAY** - [https://funpay.com/users/4526933/](https://funpay.com/users/4526933/)

***

## 1. Установка нужных библиотек и архиватора

1. **.NET Framework**

* Установите последнюю версию - [ссылка](https://drive.google.com/file/d/1rNkK5EjYN94Zv1Lz82CjJ_ovA15r42mY/view?usp=sharing)
* Запустите приложение и следуйте инструкциям

2. **Visual C++ Redistributable**

* Установите последнюю версию - [ссылка](https://drive.google.com/file/d/1-MAtvixkw43959-WtNi-VQU_weMeZsc-/view?usp=sharing)
* Запустите приложение и следуйте инструкциям

3. **DirectX**

* Установите последнюю версию - [ссылка](https://drive.google.com/file/d/19jF0U9gxYGgPWNBFyVe-dTOA0S-nOEMG/view?usp=sharing)
* Запустите приложение и следуйте инструкциям

4. **WinRAR**&#x20;

* Установите последнюю версию - [ссылка](https://drive.google.com/file/d/10_CpTVkO-4uzPlhhYki8XqnnCVlWVJLA/view?usp=sharing)

***

## 2. Отключение защитника windows

1. **Отключение Безопасность Windows**

* Перейдите в параметры системы (вы можете нажать комбинацию WIN + I)
* Откройте **Безопасность Windows**
* Отключите параметр **"Защита в реальном времени"**

<figure><img src="../.gitbook/assets/image (140).png" alt=""><figcaption></figcaption></figure>

2. Окончательно отключите **Безопасность Windows** с помощью программы **dControl**

* **Google Drive** - [ссылка для загрузки](https://drive.google.com/file/d/19G3C5Gg1KDr1W05jhwwB6xeMx8PG_IrU/view?usp=sharing) (пароль 1234)
* **Yandex Disk** - [ссылка для загрузки](https://disk.yandex.ru/d/pLPzChHbwskWNQ) (пароль 1234)
* **Mega** - [ссылка для загрузки](https://mega.nz/file/Vr9EUSKB#Sn0bze9l49paasaCZqYPkAodQwo5avSpUWVzo5f4x38)

<figure><img src="../.gitbook/assets/image (141).png" alt=""><figcaption><p><strong>Нажмите "</strong><mark style="color:red;"><strong>Отключить Защитник Windows</strong></mark><strong>"</strong> </p></figcaption></figure>

3. **Отключите изоляцию ядра.**

* Параметры => Обновление и безопасность => Безопасность Windows => Безопасность устройства => Сведения об изоляции ядра

<figure><img src="../.gitbook/assets/image (245).png" alt=""><figcaption></figcaption></figure>

4. **Отключите «Защиту на основе репутации»**

* Параметры => Обновление и безопасность => Безопасность Windows => Управление приложениями/браузером => Параметры защиты на основе репутации

<figure><img src="../.gitbook/assets/image (246).png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
Если ваш браузер блокирует загрузку, решение можно найти [здесь](../ancient/reshenie-problem-zapuska/brauzer-blokiruet-zagruzku-faila.md)
{% endhint %}

***

## **3. Удаление конфликтующего программного обеспечения**

Следующие программы необходимо **полностью удалить**, а не просто закрыть:

* **Античит FACEIT, Vanguard**
* Любой сторонний антивирус (Avast, Kaspersky, McAfee, ESET, Bitdefender и т. д.)

{% hint style="danger" %}
Если установлен FACEIT AC или сторонний антивирус, продукт **не будет работать** независимо от других настроек.
{% endhint %}

{% hint style="danger" %}
**ПОСЛЕ ВСЕХ ДЕЙСТВИЙ ПЕРЕЗАГРУЗИТЕ ПК**
{% endhint %}

***

## **4. Подготовка системы к запуску продукта**

1. <mark style="color:$danger;">**Удалите PIN-код и пароль для входа в windows**</mark>
2. Выключите: <mark style="color:red;">**Secure Boot**</mark> <mark style="color:red;"></mark><mark style="color:red;">(</mark><mark style="color:red;">**в BIOS**</mark><mark style="color:red;">)</mark> - Можно проверить по следующему пути: Вводим в поиск по **Windows** команду -> "msinfo32" -> **Состояние безопасной загрузки** (Должно быть "**Выключено**")

{% hint style="warning" %}
Если у вас игра COD, Battlefield, Delta Force, Rust то выключать <mark style="color:red;">**Secure Boot**</mark>  не требуется!
{% endhint %}

<figure><img src="../.gitbook/assets/8ec068ce-e6c7-4f32-840c-b1f11778c547.png" alt=""><figcaption><p><strong>Подобным выглядит пункт, который требуется Выключить</strong></p></figcaption></figure>

2. Включите: <mark style="color:red;">**VT-X (VT-D)**</mark> <mark style="color:red;"></mark><mark style="color:red;">|</mark> <mark style="color:red;"></mark><mark style="color:red;">**SVM Mode**</mark> <mark style="color:red;"></mark><mark style="color:red;">(AMD CPU) (Виртуализация) (в BIOS)</mark> - Можно проверить включено ли по следующему пути: Диспетчер Задач -> ЦП -> Процессор

<figure><img src="../.gitbook/assets/image (120).png" alt=""><figcaption><p><strong>Виртуализация: Включено</strong></p></figcaption></figure>

***

## 5. Установка оверлея для отображения Arcane

{% hint style="info" %}
Работа проекта "_**Ancient**_" основана на продуктах, типа "**External**", в связи с чем проект использует оверлей Вашей видеокарты для отображения продукта в самой игре.
{% endhint %}

**Для игры: PUBG&#x20;**<mark style="color:$danger;">**РАБОТАЕТ ТОЛЬКО SteelSeries**</mark>

{% hint style="info" %}
FunPay запретил давать ссылки на сторонние сайты, поэтому ссылку дать не смогу
{% endhint %}

> **SteelSeries** - <mark style="color:green;">поддерживает Полноэкранный режим:</mark>
>
> 1. Зайдите в настройки **SteelSeries**&#x20;
> 2. В разделе **Общие -> Общие** необходимо включить Sonar,&#x20;
> 3. Затем перейдите во вкладку **SONAR -> Горячие клавиши** и поставьте бинд на **Ведущий элемент - Громче** например клавиша **"F7"**,&#x20;
> 4. <mark style="color:red;">**необходимо нажимать этот бинд перед инжектом.**</mark>&#x20;
>
> **Также требуется отключить momets для корректной работы продукта.**
>
> ![](<../.gitbook/assets/image (116).png>)
>
> **видеоинструкция** - [https://kinescope.io/t8qojkzRdFxp7pjBKWT4hV](https://kinescope.io/t8qojkzRdFxp7pjBKWT4hV)

> **NVidia App** - <mark style="color:green;">НЕ поддерживает полноэкранный режим:</mark>
>
> Для использования NVidia app overlay, необходимо открыть настройки, перейти в Generals и <mark style="color:red;">**включить IN-GAME OVERLAY**</mark>

> _**Medal** - <mark style="color:green;">НЕ поддерживает полноэкранный режим:</mark>_\
> _для пользователей из России потребуется VPN. Для использования необходимо скачать оверлей и зарегистрироваться._

> _Discord - <mark style="color:green;">НЕ поддерживает полноэкранный режим:</mark> Для использования необходимо_&#x20;
>
> 1. &#x20;_зайти в настройки в разделе "игровой оверлей" включить оверлей, отключить "устаревший оверлей"._
>
> _\*Если в разделе текущая активность появляется надпись "нет доступных оверлеев" нужно выключить и включить оверлей снова._
>
> 2. _зайти в настройки в разделе "система" включить " включить аппаратное ускорение"_

{% hint style="info" %}
Меню теперь отображается примерно через 1-2 минуты.

Это сделано из соображений безопасности.
{% endhint %}

***

## **6. Запуск Arcane**

1. Скачать лоадер по одной из ссылок ниже. И поместить его в любом месте (желательно создать отдельную папку под него)\
   Loader: [https://storage.e-arcane.com/LoaderArcane.zip<br>](https://storage.e-arcane.com/LoaderArcane.zip)Mirror 1: [https://mega.nz/folder/SFEijIYB#ItpPdnVINK3H-rQXK6DJjw<br>](https://mega.nz/folder/SFEijIYB#ItpPdnVINK3H-rQXK6DJjw)Mirror 2: [https://disk.yandex.ru/d/68JncC0ROmFEzA](https://disk.yandex.ru/d/68JncC0ROmFEzA)&#x20;
2.  Запустить файл софта от имени администратора.


3.  Дождитесь обновление лоадера и запустите его снова.


4.  Введите ваш ключ и нажмите "Enter" (Чтобы ввести ключ в лоадер, после его копирования, используйте правую кнопку мыши в CMD лоадере)


5.  Нажмите "Да" если вам нужно очистить следы предыдущих банов


6.  Нажмите "Да" если вам нужен спуфер


7.  Лоадер автоматически закроется после успешной загрузки


8.  Запустить игру.


9. Меню появится автоматически.\
   Открыть / Закрыть меню можно клавишей "Home или Insert"\
   Для выгрузки софта используйте клавишу "END"
