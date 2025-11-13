# Процессор LIM – собственная архитектура

Этот репозиторий содержит проект собственного процессора \textbf{LIM}, предназначенного для экспериментов с низкоуровневым программированием и понимания принципов работы процессора на программном уровне.

---

## Описание архитектуры

Процессор \textbf{LIM} был спроектирован как простая, но функционально полная архитектура, которая позволяет:
- Выполнять базовые арифметические и логические операции.
- Работать с микропрограммами и микроинструкциями.
- Гибко управлять регистрами, ALU и управляющим блоком.

Эта работа сосредоточена исключительно на программной части процессора, что позволяет понять его работу без глубоких знаний о физических элементах или всей архитектуре. Программная модель — это первый шаг перед возможной реализацией физической модели.

---

## Содержимое репозитория

- `LIM_Processor.circ` – файл для симулятора Logisim с полной схемой процессора.
- `README.md` – документация и описание проекта.
- Примеры микроинструкций и программ для процессора LIM.

---

## Использование

1. Скачайте файл `LIM_Processor.circ`.
2. Откройте его в Logisim (https://github.com/reds-heig/Logisim-evolution или другой совместимый симулятор).
3. Изучите внутреннюю структуру процессора, микроинструкции и регистры.
4. Экспериментируйте с собственными программами и модификациями.

---

## Будущие улучшения

Возможные направления дальнейшей разработки:
- Реализация управляющей логики на уровне транзисторов.
- Расширение процессора дополнительными регистрами и операциями ALU.
- Поддержка более сложных алгоритмов и управляющих структур.

---

## Лицензия

Проект свободен для экспериментов и обучения. Вы можете модифицировать и распространять его по своему усмотрению.


# Procesor LIM – vlastná architektúra

Tento repozitár obsahuje návrh vlastného procesora \textbf{LIM}, ktorý slúži na experimentovanie s nízkoúrovňovým programovaním a pochopenie princípov fungovania procesora na softvérovej úrovni.

---

## Popis architektúry

Procesor \textbf{LIM} bol navrhnutý ako jednoduchá, ale funkčne kompletná architektúra, ktorá umožňuje:
- Vykonávanie základných aritmetických a logických operácií.
- Prácu s mikroporgramami a mikroinštrukciami.
- Flexibilnú manipuláciu s registrami, ALU a riadiacou jednotkou.

Táto práca sa sústreďuje výhradne na programovú časť procesora, čo umožňuje porozumieť jeho fungovaniu bez hlbokých znalostí fyzických prvkov alebo celej architektúry. Softvérový návrh je prvým krokom pred implementáciou v reálnej fyzickej podobe.

---

## Obsah repozitára

- `LIM_Processor.circ` – súbor pre simulátor Logisim s kompletným zapojením procesora.
- `README.md` – dokumentácia a popis projektu.
- Príklady mikroinštrukcií a programov pre LIM procesor.

---

## Použitie

1. Stiahnite si súbor `LIM_Processor.circ`.
2. Otvorte ho v Logisim (https://github.com/reds-heig/Logisim-evolution alebo iný kompatibilný simulátor).
3. Preskúmajte vnútornú štruktúru procesora, mikroinštrukcie a registre.
4. Experimentujte s vlastnými programami a modifikáciami.

---

## Budúce vylepšenia

Možné smery budúceho vývoja:
- Implementácia riadiacej logiky na úrovni tranzistorov.
- Rozšírenie procesora o ďalšie registre a operácie ALU.
- Podpora komplexnejších algoritmov a riadiacich štruktúr.

---

## Licencia

Projekt je voľne dostupný na experimentovanie a učenie. Môžete ho upravovať a zdieľať podľa vlastných potrieb.