# RAYMARK — справочник кодов ошибок ЧПУ и лазерного оборудования

В справочнике 25 карточек по ошибкам контроллеров ЧПУ, датчиков высоты, лазерных источников, чиллеров и сварочного оборудования. По каждой записи указаны марка, код или надпись на экране, модель или серия, краткое пояснение RAYMARK и ссылка на подробную карточку. Производители используют одинаковые коды для разных неисправностей, поэтому сверяйте полную модель узла и сообщение на дисплее.

| Узел | Марка и сообщение | Что означает |
|---|---|---|
| Чиллеры | TEYU · [E7](https://raymark.ru/kody-oshibok/chiller/teyu-e7) | В зависимости от модели сообщение связано с насосом, расходом охлаждающей воды или датчиком. По сочетанию модели и надписи на экране найдите свою строку в карточке. |
| Чиллеры | TEYU · [E12](https://raymark.ru/kody-oshibok/chiller/teyu-e12) | В одних сериях код относится к превышению давления холодильного контура, в других — к уровню воды или другому узлу. Проверьте точную модель и текст на дисплее. |
| Чиллеры | Hanli · [E12](https://raymark.ru/kody-oshibok/chiller/hanli-e12) | На перечисленных моделях чиллер обнаружил недостаточный проток в контуре нормальной температуры. |
| Чиллеры | Hanli · [E11](https://raymark.ru/kody-oshibok/chiller/hanli-e11) | Температура воды на выходе контура нормальной температуры упала ниже порога чиллера. |
| Системы ЧПУ и контроллеры | Trocen · [Opened Protected!](https://raymark.ru/kody-oshibok/sistema-chpu/trocen-opened-protected) | Контроллер приостановил работу по сигналу защиты крышки. |
| Системы ЧПУ и контроллеры | Ruida · [Limit trigger](https://raymark.ru/kody-oshibok/sistema-chpu/ruida-limit-trigger) | Контроллер зарегистрировал сигнал концевого выключателя. Какие оси и входы проверять, зависит от модели и полного сообщения. |
| Датчики высоты | Friendess · [Z axis servo alarm](https://raymark.ru/kody-oshibok/datchik-vysoty/friendess-z-axis-servo-alarm) | Программа получила сигнал неисправности от привода вертикальной оси. |
| Системы ЧПУ и контроллеры | Ruida · [Cover protection](https://raymark.ru/kody-oshibok/sistema-chpu/ruida-cover-protection) | Контроллер остановил обработку по сигналу защитного входа. Сверьте сообщение и модель, чтобы различить защиту кожуха и другие сигналы. |
| Датчики высоты | Weihong · [Registration Expired](https://raymark.ru/kody-oshibok/datchik-vysoty/weihong-registration-expired) | Контроллер слежения сообщает об окончании срока его регистрации. |
| Системы ЧПУ и контроллеры | Ruida · [The border crosses the line](https://raymark.ru/kody-oshibok/sistema-chpu/ruida-the-border-crosses-the-line) | Траектория задания выходит за границы рабочего поля, заданные в контроллере. |
| Лазерные источники | Raycus · [Err 8](https://raymark.ru/kody-oshibok/lazernyj-istochnik/raycus-err-8) | Источник зафиксировал проблему питания. В руководстве среди возможных причин указаны блок питания и скачки входного напряжения. |
| Датчики высоты | Friendess · [Use period has expired](https://raymark.ru/kody-oshibok/datchik-vysoty/friendess-use-period-has-expired) | Система сообщает, что зарегистрированный срок использования закончился. |
| Датчики высоты | Friendess · [Capacity is 0](https://raymark.ru/kody-oshibok/datchik-vysoty/friendess-capacity-is-0) | Контроллер высоты не получает измеряемой ёмкости между соплом и листом. |
| Сварка и очистка | RelFar · [Safety lock alarm](https://raymark.ru/kody-oshibok/svarka-i-ochistka/relfar-safety-lock-alarm) | По сигналу защитной блокировки излучение остановлено. Показание зависит от цепи контроля контакта с деталью. |
| Чиллеры | Hanli · [E10](https://raymark.ru/kody-oshibok/chiller/hanli-e10) | Чиллер зафиксировал превышение температуры воды в контуре нормальной температуры. |
| Лазерные источники | Raycus · [Err 9](https://raymark.ru/kody-oshibok/lazernyj-istochnik/raycus-err-9) | Источник выявил превышение тока или напряжения в цепи питания лазера. |
| Лазерные источники | IPG · [Bit 6](https://raymark.ru/kody-oshibok/lazernyj-istochnik/ipg-bit-6) | Источник сообщает о потере цифровой связи с внутренним лазерным модулем. |
| Лазерные источники | Raycus · [Err 4](https://raymark.ru/kody-oshibok/lazernyj-istochnik/raycus-err-4) | Измеренная выходная мощность отклонилась от заданной за пределы допуска источника. |
| Лазерные источники | Maxphotonics · [MO Alarm](https://raymark.ru/kody-oshibok/lazernyj-istochnik/maxphotonics-mo-alarm) | Источник сообщает о неисправности задающего генератора. |
| Датчики высоты | Friendess · [Out of Z range](https://raymark.ru/kody-oshibok/datchik-vysoty/friendess-out-of-z-range) | Перемещение вертикальной оси вышло за диапазон, заданный в системе. |
| Чиллеры | Hanli · [E05](https://raymark.ru/kody-oshibok/chiller/hanli-e05) | Чиллер обнаружил недостаточный поток через низкотемпературный контур лазера. |
| Чиллеры | TEYU · [E6](https://raymark.ru/kody-oshibok/chiller/teyu-e6) | На разных моделях код относится к расходу воды, её уровню или датчику температуры окружающего воздуха. Для расшифровки сопоставьте модель и надпись на экране. |
| Чиллеры | TEYU · [E13](https://raymark.ru/kody-oshibok/chiller/teyu-e13) | В зависимости от серии код может относиться к давлению хладагента, датчику температуры нагнетания или потоку воды. |
| Чиллеры | TEYU · [E11](https://raymark.ru/kody-oshibok/chiller/teyu-e11) | В зависимости от серии код может указывать на перегрузку насоса, показания датчика температуры или срабатывание защиты компрессора. |
| Чиллеры | TEYU · [E10](https://raymark.ru/kody-oshibok/chiller/teyu-e10) | В разных сериях код связан с насосом, контролем уровня воды или датчиком температуры помещения. |

[Скачать CSV со списком моделей и ссылками на руководства](data/error_codes_ru.csv). Формат полей описан в [справке к данным](docs/format.md). Новые карточки и подробные пояснения доступны в [справочнике RAYMARK на raymark.ru](https://raymark.ru/kody-oshibok/).
