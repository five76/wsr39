Имя устройства
##############

Команда hostnamectl
*******************

Во многих systemd-based дистрибутивах есть утилита hostnamectl.

Воспользуемся командой hostnamectl, чтобы установить новое значение Hostname равным HQ-RTR

Используетсятся аргумент set-hostname:

::

	hostnamectl set-hostname HQ-RTR

::

	exit
	
Войти в систему повторно

Узнать имя хоста

::

	hostname

.. figure:: img/hostname_01.png
       :scale: 100%
       :align: center
       :alt: asda


Конфигурационный файлы /etc/hostname и /etc/hosts
*************************************************

Еще один способ изменения Hostname — это ручное редактирование файла **/etc/hostname** и файла **/etc/hosts**.

Радактирование файла /etc/hostname

::

	vim /etc/hostname

Изменить текущее значение в файле на новое:

::

	HQ-RTR

Сохранить и закрыть файл:

::

	ESQ -> :wq


/etc/hosts
==========

..note:: Файл **/etc/hosts** — это простой текстовый файл, который позволяет вручную сопоставить доменные имена с IP-адресами на конкретном компьютере. Записи в этом файле имеют приоритет над данными, полученными от DNS-серверов. 

1. Открыть файл:

::

	vim /etc/hosts
	
2. Найти строку вида **127.0.0.1 localhost** 

.. figure:: img/hostname_02.png
       :scale: 100%
       :align: center
       :alt: asda

и впиcать новое имя хоста

.. figure:: img/hostname_03.png
       :scale: 100%
       :align: center
       :alt: asda
	
Сохранить и закрыть файл:

::

	ESQ -> :wq