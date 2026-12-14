IPTABLES
########

**Netfilter** — это код, который выполняется на уровне ядра операционной системы. Для
изменений правил фильтрации на уровне пользователя используется программа iptables.

**iptables** - утилита командной строки, является стандартным интерфейсом управления
работой межсетевого экрана (брандмауэра) netfilter для ядер Linux, начиная с версии 2.4.
Для использования утилиты IPTables требуются привилегии суперпользователя (root).
Иногда под словом IPTables имеется в виду и сам межсетевой экран Netfilter.

Основные понятия
****************

**Правило** — состоит из критерия, действия и счетчика. Если пакет соответствует критерию, к
нему применяется действие, и он учитывается счетчиком. Критерия может и не быть — тогда
неявно предполагается критерий «все пакеты». Указывать действие тоже не обязательно — в
отсутствие действия правило будет работать только как счетчик.

**Критерий** — логическое выражение, анализирующее свойства пакета и/или соединения и
определяющее, попадает ли данный конкретный пакет под действие текущего правила.

**Действие** — описание действия, которое нужно проделать с пакетом и/или соединением в
том случае, если они попадают под критерий этого правила.

**Счетчик** — компонент правила, обеспечивающий учёт количества пакетов, которые попали
под критерий данного правила. Также счетчик учитывает суммарный объём таких пакетов в байтах.

**Цепочка** — упорядоченная последовательность правил. Цепочки можно разделить
на пользовательские и базовые.

**Базовая цепочка** — цепочка, создаваемая по умолчанию при инициализации таблицы.
Каждый пакет, в зависимости от того, предназначен ли он самому хосту, сгенерирован им или
является транзитным, должен пройти положенный ему набор базовых цепочек различных таблиц.
Кроме того, базовая цепочка отличается от пользовательской наличием «действия по умолчанию»
(default policy). Это действие применяется к тем пакетам, которые не были обработаны другими
правилами этой цепочки и вызванных из неё цепочек. Имена базовых цепочек всегда записываются
в верхнем регистре (PREROUTING, INPUT, FORWARD, OUTPUT, POSTROUTING).

Базовые цепочки:

**PREROUTING** — пакеты до принятия решения о маршрутизации. Т.е. пакеты, которые
только пришли на хост и еще неизвестно, куда они будут направлены дальше, программному
обеспечению самого компьютера или уйдут через другой интерфейс.

**POSTROUTING** — пакеты, которые гарантированно уходят с компьютера. Это могут быть
как транзитные пакеты, так и сгенерированные программным обеспечением узла.

**INPUT** — пакеты, предназначенные для программ, работающих на хосте.

**OUTPUT** — пакеты, сгенерированные программами, работающими данной машине.
Причем, еще неизвестно, куда они будут направлены дальше: обратно к узлу или покинут его.

**FORWARD** — транзитные пакеты.

**Пользовательская цепочка** — цепочка, созданная пользователем. Может использоваться
только в пределах своей таблицы. Рекомендуется не использовать для таких цепочек имена в
верхнем регистре, чтобы избежать путаницы с базовыми цепочками и встроенными действиями.

**Таблица** — совокупность базовых и пользовательских цепочек, объединённых общим
функциональным назначением. Имена таблиц (как и модулей критериев) записываются в нижнем
регистре, так как в принципе не могут конфликтовать с именами пользовательских цепочек. При
вызове команды iptables таблица указывается в формате **-t [имя_таблицы]**. При отсутствии явного
указания, используется таблица **filter**

.. figure:: img/ipt_01.png
       :scale: 100 %
       :align: center
       :alt: asda
	   
**Порядок прохождения таблиц и цепочек**

Пакет проходит последовательно через некоторые таблицы и цепочки в них.
1. Транзитные пакеты (следуют через узел далее)

2. Входящие(предназначены данному хосту)

3. Исходящие пакеты (сгенерированы программным обеспечением узла)

Пакет всегда сначала попадает в таблицу **mangle**, а затем в остальные таблицы маршрута

Команды IPTABLES
****************

**Iptables** — это программа, которой все параметры передаются в виде аргументов командной
строки. За один вызов программы — одна команда. 

Одной командой **iptables** изменяет только одну таблицу. Для определения, с какой таблицей
будет работать программа, используется опция **-t**, после которой указывается соответствующая
таблица: **filter**, **nat** или **mangle**. Если опция не указана, программа по умолчанию работает с
таблицей **filter**.

Посредством команд **iptables** сообщается, что предполагается сделать. Обычно
предполагается одно из двух действий - добавление нового правила в цепочку или удаление
существующего правила из той или иной таблицы.

Команда должна быть указана всегда. Список доступных команд можно просмотреть с
помощью команды iptables --help

Синтаксис и структура команды
++++++++++++++++++++++++++++++++++

::

	iptables [-t таблица] команда цепочка критерии -j действие
	
Три обязательных к пониманию части:3 источника

- **команда** — что сделать с правилом (-A, -D, -L, -F, -P…);

- **критерий (match)** — каким пакетам это правило применяется (-p, -s, --dport, -i…). Несколько критериев в одном правиле объединяются логическим "И";

- **действие (-j)** — что сделать с совпавшим пакетом: ACCEPT, DROP, REJECT, LOG, DNAT, MASQUERADE.

Критерии и команды бывают в полной и сокращённой форме (** --append / -A**). 

Перед большинством критериев можно ставить ! — логическое отрицание ("не tcp", "не с этого IP").

Порядок проверки: 

- пакет идёт по цепочке с первого правила; 

- при первом совпадении применяется действие и обработка прекращается (для терминальных действий ACCEPT/DROP/REJECT). 

- Не совпавший ни с чем пакет получает политику цепочки по умолчанию.

.. raw:: html

	<style>
     .sphinx-custom-table {
       border-collapse: collapse;
       width: 100%;
     }
     .sphinx-custom-table th,
     .sphinx-custom-table td {
       border: 1px solid #444;
       padding: 6px 8px;
     }
    </style>
	
	<table class="sphinx-custom-table"> 
    <thead>
		<tr>
		  <th>Команда</th>
		  <th>Полная форма</th>
		  <th>Назначение</th>
		  <th>Пример</th>
		</tr>
	  </thead>
	  <tbody>
		<tr>
		  <td><code>-A</code></td>
		  <td><code>--append</code></td>
		  <td>добавить правило в конец цепочки</td>
		  <td><code>iptables -A INPUT -p tcp --dport 22 -j ACCEPT</code></td>
		</tr>
		<tr>
		  <td><code>-I</code></td>
		  <td><code>--insert</code></td>
		  <td>вставить в начало; <code>-I INPUT 3</code> — на позицию 3</td>
		  <td><code>iptables -I INPUT -i lo -j ACCEPT</code></td>
		</tr>
		<tr>
		  <td><code>-D</code></td>
		  <td><code>--delete</code></td>
		  <td>удалить: по номеру строки или точным текстом правила</td>
		  <td><code>iptables -D INPUT 2</code> / <code>iptables -D INPUT -s 10.0.0.1 -j DROP</code></td>
		</tr>
		<tr>
		  <td><code>-R</code></td>
		  <td><code>--replace</code></td>
		  <td>заменить правило по номеру</td>
		  <td><code>iptables -R INPUT 3 -p tcp --dport 22 -j ACCEPT</code></td>
		</tr>
		<tr>
		  <td><code>-C</code></td>
		  <td><code>--check</code></td>
		  <td>проверить, есть ли такое правило в цепочке</td>
		  <td><code>iptables -C INPUT -p tcp --dport 22 -j ACCEPT</code></td>
		</tr>
		<tr>
		  <td><code>-L</code></td>
		  <td><code>--list</code></td>
		  <td>показать правила цепочки (все, если цепочка не указана)</td>
		  <td><code>iptables -L INPUT -n -v --line-numbers</code></td>
		</tr>
		<tr>
		  <td><code>-S</code></td>
		  <td><code>--list-rules</code></td>
		  <td>построчный вывод всех правил (удобно для копирования)</td>
		  <td><code>iptables -S INPUT</code></td>
		</tr>
		<tr>
		  <td><code>-F</code></td>
		  <td><code>--flush</code></td>
		  <td>очистить правила цепочки; без аргумента — всей таблицы</td>
		  <td><code>iptables -F INPUT</code> / <code>iptables -t nat -F</code></td>
		</tr>
		<tr>
		  <td><code>-Z</code></td>
		  <td><code>--zero</code></td>
		  <td>обнулить счётчики пакетов/байт</td>
		  <td><code>iptables -Z INPUT</code></td>
		</tr>
		<tr>
		  <td><code>-N</code></td>
		  <td><code>--new-chain</code></td>
		  <td>создать пользовательскую цепочку</td>
		  <td><code>iptables -N WEB</code></td>
		</tr>
		<tr>
		  <td><code>-X</code></td>
		  <td><code>--delete-chain</code></td>
		  <td>удалить пользовательскую цепочку (только пустую)</td>
		  <td><code>iptables -X WEB</code></td>
		</tr>
		<tr>
		  <td><code>-E</code></td>
		  <td><code>--rename-chain</code></td>
		  <td>переименовать пользовательскую цепочку</td>
		  <td><code>iptables -E WEB WEB-ALLOW</code></td>
		</tr>
		<tr>
		  <td><code>-P</code></td>
		  <td><code>--policy</code></td>
		  <td>политика по умолчанию для встроенной цепочки (ACCEPT/DROP)</td>
		  <td><code>iptables -P INPUT DROP</code></td>
		</tr>
	  </tbody>
	</table>
	
Критерии отбора пакетов
=======================

При добавлении правила необходимо указывать критерии отбора пакетов, на которых это
правило будет работать. Правила можно условно разделить на несколько групп:

- **Общие критерии** — не зависят от типа протокола и не требуют загрузки специальных
модулей.

- **Неявные критерии** — зависят от типа протокола и не требуют загрузки специальных
модулей.

- **Явные критерии** — перед использованием требуют явной загрузки специальных модулей.
В одном правиле можно указывать сразу несколько разных критериев отбора пакетов. Один и тот
же критерий указывать нельзя.

Если в правиле отбора пакета критерий не определѐн, значит возможно любое значение
критерия.

**Общие критерии**

.. raw:: html

	<style>
     .sphinx-custom-table {
       border-collapse: collapse;
       width: 100%;
     }
     .sphinx-custom-table th,
     .sphinx-custom-table td {
       border: 1px solid #444;
       padding: 6px 8px;
     }
    </style>
	
	<table class="sphinx-custom-table"> 
	  <thead>
		<tr>
		  <th>Критерий</th>
		  <th>Что проверяет</th>
		  <th>Пример</th>
		</tr>
	  </thead>
	  <tbody>
		<tr>
		  <td><code>-p tcp/udp/icmp</code></td>
		  <td>протокол (можно номером: <code>-p 6</code> = tcp)</td>
		  <td><code>-p tcp</code></td>
		</tr>
		<tr>
		  <td><code>-s адрес/подсеть</code></td>
		  <td>источник (IP или сеть)</td>
		  <td><code>-s 192.168.1.0/24</code></td>
		</tr>
		<tr>
		  <td><code>-d адрес/подсеть</code></td>
		  <td>получатель</td>
		  <td><code>-d 10.0.0.5</code></td>
		</tr>
		<tr>
		  <td><code>-i интерфейс</code></td>
		  <td>входящий интерфейс</td>
		  <td><code>-i eth0</code></td>
		</tr>
		<tr>
		  <td><code>-o интерфейс</code></td>
		  <td>исходящий интерфейс</td>
		  <td><code>-o eth1</code></td>
		</tr>
		<tr>
		  <td><code>-f</code></td>
		  <td>фрагмент фрагментированного пакета (<code>! -f</code> — не фрагмент)</td>
		  <td><code>-f</code></td>
		</tr>
	  </tbody>
	</table>
	
**Неявные критерии**

Критерии, которые подгружаются неявно и становятся доступны, например при указании
критерия, например **--protocol tcp**. Существует три автоматически подгружаемых расширения,
это **TCP** критерии, **UDP** критерии и **ICMP** критерии.

.. raw:: html

	<style>
     .sphinx-custom-table {
       border-collapse: collapse;
       width: 100%;
     }
     .sphinx-custom-table th,
     .sphinx-custom-table td {
       border: 1px solid #444;
       padding: 6px 8px;
     }
    </style>
	
	<table class="sphinx-custom-table"> 
	  <thead>
		<tr>
		  <th>Критерий</th>
		  <th>Что проверяет</th>
		  <th>Пример</th>
		</tr>
	  </thead>
	  <tbody>
		<tr>
		  <td><code>--dport порт[:порт]</code></td>
		  <td>порт назначения (диапазон через двоеточие)</td>
		  <td><code>--dport 22</code>, <code>--dport 1024:65535</code></td>
		</tr>
		<tr>
		  <td><code>--sport порт[:порт]</code></td>
		  <td>порт источника</td>
		  <td><code>--sport 53</code></td>
		</tr>
		<tr>
		  <td><code>--tcp-flags</code></td>
		  <td>конкретные TCP-флаги</td>
		  <td><code>--tcp-flags SYN,ACK SYN</code></td>
		</tr>
		<tr>
		  <td><code>--syn</code></td>
		  <td>пакет с флагом SYN (начало соединения)</td>
		  <td><code>--syn</code></td>
		</tr>
		<tr>
		  <td><code>--icmp-type</code></td>
		  <td>тип ICMP</td>
		  <td><code>--icmp-type echo-request</code></td>
		</tr>
	  </tbody>
	</table>


**Явные критерии**

Должны быть загружены явно, с помощью ключа **-m** или **--match**. Так, например, если мы
собираемся использовать критерии state, то мы должны явно указать это в строке правила:
**-m state** левее используемого критерия.

.. raw:: html

	<style>
     .sphinx-custom-table {
       border-collapse: collapse;
       width: 100%;
     }
     .sphinx-custom-table th,
     .sphinx-custom-table td {
       border: 1px solid #444;
       padding: 6px 8px;
     }
    </style>
	
	<table class="sphinx-custom-table"> 
	  <thead>
		<tr>
		  <th>Модуль</th>
		  <th>Что добавляет</th>
		  <th>Пример</th>
		</tr>
	  </thead>
	  <tbody>
		<tr>
		  <td><code>-m state --state NEW,ESTABLISHED,RELATED</code></td>
		  <td>состояние соединения</td>
		  <td><code>-m state --state ESTABLISHED,RELATED -j ACCEPT</code></td>
		</tr>
		<tr>
		  <td><code>-m conntrack --ctstate …</code></td>
		  <td>то же, современный вариант state</td>
		  <td><code>-m conntrack --ctstate NEW,ESTABLISHED</code></td>
		</tr>
		<tr>
		  <td><code>-m multiport --dports 22,80,443</code></td>
		  <td>несколько портов в одном правиле (до 15, только с <code>-p tcp/udp</code>)</td>
		  <td><code>-p tcp -m multiport --dports 22,80,443 -j ACCEPT</code></td>
		</tr>
		<tr>
		  <td><code>-m connlimit --connlimit-above N</code></td>
		  <td>лимит параллельных соединений</td>
		  <td><code>--connlimit-above 3 -j REJECT</code></td>
		</tr>
		<tr>
		  <td><code>-m limit --limit 5/min</code></td>
		  <td>ограничение частоты (для LOG)</td>
		  <td><code>-m limit --limit 5/min -j LOG</code></td>
		</tr>
		<tr>
		  <td><code>-m recent --update --seconds 180 --hitcount 4</code></td>
		  <td>отслеживание «недавних» адресов (защита от перебора)</td>
		  <td>см. пример ниже</td>
		</tr>
		<tr>
		  <td><code>-m comment --comment "текст"</code></td>
		  <td>поясняющий комментарий к правилу</td>
		  <td><code>-m comment --comment "Allow SSH"</code></td>
		</tr>
	  </tbody>
	</table>
	
Действия и переходы
===================

Действия и переходы сообщают правилу, что необходимо выполнить, если пакет
соотвествует заданному критерию. Чаще всего употребляются действия **ACCEPT** и **DROP**.


.. raw:: html

	<style>
     .sphinx-custom-table {
       border-collapse: collapse;
       width: 100%;
     }
     .sphinx-custom-table th,
     .sphinx-custom-table td {
       border: 1px solid #444;
       padding: 6px 8px;
     }
    </style>
	
	<table class="sphinx-custom-table"> 
	  <thead>
		<tr>
		  <th>Действие</th>
		  <th>Что делает</th>
		  <th>Когда</th>
		</tr>
	  </thead>
	  <tbody>
		<tr>
		  <td><code>ACCEPT</code></td>
		  <td>пропустить пакет</td>
		  <td>разрешённый трафик</td>
		</tr>
		<tr>
		  <td><code>DROP</code></td>
		  <td>отбросить без ответа</td>
		  <td>«хост молчит», скрытность</td>
		</tr>
		<tr>
		  <td><code>REJECT</code></td>
		  <td>отбросить + ICMP-ошибка отправителю</td>
		  <td>диагностика, понятный отказ</td>
		</tr>
		<tr>
		  <td><code>LOG</code></td>
		  <td>записать в журнал (<code>--log-prefix</code>, <code>--log-level</code>) и продолжить</td>
		  <td>отладка, мониторинг</td>
		</tr>
		<tr>
		  <td><code>DNAT</code></td>
		  <td>подменить адрес назначения (<code>--to-destination</code>)</td>
		  <td>проброс портов, <code>nat PREROUTING</code></td>
		</tr>
		<tr>
		  <td><code>SNAT</code></td>
		  <td>подменить адрес источника (<code>--to-source</code>)</td>
		  <td>шлюз с фиксированным внешним IP, <code>nat POSTROUTING</code></td>
		</tr>
		<tr>
		  <td><code>MASQUERADE</code></td>
		  <td>SNAT с динамическим адресом интерфейса</td>
		  <td>шлюз с DHCP/PPP внешним IP</td>
		</tr>
		<tr>
		  <td><code>REDIRECT</code></td>
		  <td>перенаправить на другой порт этой же машины</td>
		  <td>проксирование</td>
		</tr>
		<tr>
		  <td><code>RETURN</code></td>
		  <td>выйти из пользовательской цепочки обратно в вызывающую</td>
		  <td>конец своей цепочки</td>
		</tr>
		<tr>
		  <td><code>QUEUE</code></td>
		  <td>передать пакет пользовательскому приложению</td>
		  <td>DPI, обработка в userspace</td>
		</tr>
	  </tbody>
	</table>
	
Примеры
********

Просмотр и диагностика
''''''''''''''''''''''

::

	iptables -L -n -v --line-numbers     # всё, с номерами и счётчиками
	iptables -L INPUT -n                 # только INPUT
	iptables -S                          # построчно, удобно для бэкапа
	iptables -t nat -L -vn               # nat по умолчанию не виден!

Базовая защита сервера (порядок критичен — SSH до DROP)
''''''''''''''''''''''''''''''''''''''''''''''''''''''''

::

	iptables -A INPUT -i lo -j ACCEPT
	iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
	iptables -A INPUT -p tcp --dport 22 -j ACCEPT
	iptables -A INPUT -p tcp --dport 80 -j ACCEPT
	iptables -A INPUT -p tcp --dport 443 -j ACCEPT
	iptables -P INPUT DROP
	iptables -P FORWARD DROP
	iptables -P OUTPUT ACCEPT

Блокировка по IP
'''''''''''''''''

::

	iptables -A INPUT -s 172.10.10.1 -j DROP              # весь входящий с IP
	iptables -A INPUT -s 192.168.111.1 -j ACCEPT          # разрешить весь с IP
	iptables -A INPUT -i eth0 -s 192.168.252.10 -j DROP   # с конкретного интерфейса

Порты: один, несколько, диапазон
================================

::

	# По одному правилу на порт
	iptables -A INPUT -p tcp --dport 22 -j ACCEPT
	iptables -A INPUT -p tcp --dport 80 -j ACCEPT
	iptables -A INPUT -p tcp --dport 443 -j ACCEPT

	# Одним правилом — до 15 портов (multiport, обязателен -p)
	iptables -A INPUT -p tcp -m multiport --dports 22,80,443 -j ACCEPT

	# Диапазон
	iptables -A INPUT -p tcp --dport 1024:65535 -j ACCEPT

Ограничение соединений
=======================

::

	# Не больше 3 одновременных SSH с одного клиента
	iptables -A INPUT -p tcp --syn --dport 22 -m connlimit --connlimit-above 3 -j REJECT

	# Не больше 20 HTTP с одной /24-сети
	iptables -A INPUT -p tcp --syn --dport 80 -m connlimit --connlimit-above 20 --connlimit-mask 24 -j DROP

Защита SSH от перебора (recent)
================================

::

	iptables -A INPUT -p tcp --dport 22 -m state --state NEW -m recent --update --seconds 180 --hitcount 4 --name DEFAULT --rsource -j DROP
	iptables -A INPUT -p tcp --dport 22 -m state --state NEW -j ACCEPT

Логирование запрета (не чаще 5 записей в минуту)
==================================================

::

	iptables -A INPUT -m limit --limit 5/min -j LOG --log-prefix "iptables denied: " --log-level 7
	iptables -A INPUT -j REJECT

NAT
===

::

	# Маскарад всей локальной сети под внешний интерфейс
	iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o eth0 -j MASQUERADE

	# Проброс внешнего 8080 на внутренний сервер
	iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 8080 -j DNAT --to-destination 192.168.1.10:80

	# REDIRECT: локальный прокси, порт 80 → 8080 этой же машины
	iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 8080

Отрицание (!)
=============

::

	# Всё, кроме tcp
	iptables -A INPUT ! -p tcp -j ACCEPT

	# Все, кроме подсети 192.168.1.0/24
	iptables -A INPUT ! -s 192.168.1.0/24 -j DROP