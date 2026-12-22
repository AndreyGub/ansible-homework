## Домашнее задание к занятию 1 «Введение в Ansible» Губайдуллин Андрей Фаритович

Подготовка к выполнению
Установите Ansible версии 2.10 или выше.
Создайте свой публичный репозиторий на GitHub с произвольным именем.
Скачайте Playbook из репозитория с домашним заданием и перенесите его в свой репозиторий.
Основная часть
Попробуйте запустить playbook на окружении из test.yml, зафиксируйте значение, которое имеет факт some_fact для указанного хоста при выполнении playbook.
Найдите файл с переменными (group_vars), в котором задаётся найденное в первом пункте значение, и поменяйте его на all default fact.
Воспользуйтесь подготовленным (используется docker) или создайте собственное окружение для проведения дальнейших испытаний.
Проведите запуск playbook на окружении из prod.yml. Зафиксируйте полученные значения some_fact для каждого из managed host.
Добавьте факты в group_vars каждой из групп хостов так, чтобы для some_fact получились значения: для deb — deb default fact, для el — el default fact.
Повторите запуск playbook на окружении prod.yml. Убедитесь, что выдаются корректные значения для всех хостов.
При помощи ansible-vault зашифруйте факты в group_vars/deb и group_vars/el с паролем netology.
Запустите playbook на окружении prod.yml. При запуске ansible должен запросить у вас пароль. Убедитесь в работоспособности.
Посмотрите при помощи ansible-doc список плагинов для подключения. Выберите подходящий для работы на control node.
В prod.yml добавьте новую группу хостов с именем local, в ней разместите localhost с необходимым типом подключения.
Запустите playbook на окружении prod.yml. При запуске ansible должен запросить у вас пароль. Убедитесь, что факты some_fact для каждого из хостов определены из верных group_vars.
Заполните README.md ответами на вопросы. Сделайте git push в ветку master. В ответе отправьте ссылку на ваш открытый репозиторий с изменённым playbook и заполненным README.md.
Предоставьте скриншоты результатов запуска команд.


## Ответ: 
1. <img width="1123" height="402" alt="image" src="https://github.com/user-attachments/assets/db143402-05ce-499e-877c-64b42754c061" />
Задача Print fact вывела:

json
"msg": 12
failed=0, changed=0 — плейбук отработал корректно и идемпотентно.

Значение some_fact для test.yml = 12


2. <img width="1121" height="380" alt="image" src="https://github.com/user-attachments/assets/f77e988e-eee1-48b1-a7de-94c2b71a665b" />
3. Запуск плейбука на prod.yml
   <img width="1134" height="539" alt="image" src="https://github.com/user-attachments/assets/452aee76-2c74-4bd3-aa81-36fab3253e6d" />
5. Добавьте факты в group_vars каждой из групп хостов так, чтобы для some_fact получились значения: для deb — deb default fact, для el — el default fact.
<img width="1119" height="531" alt="image" src="https://github.com/user-attachments/assets/b0bbe4d0-0ff3-4884-9b89-3d88d963ed0d" />

6. При помощи ansible-vault зашифруйте факты в group_vars/deb и group_vars/el с паролем netology.
   <img width="1124" height="181" alt="image" src="https://github.com/user-attachments/assets/9ea5156f-0a78-4ddd-831d-ef013aebbec0" />

   <img width="1122" height="397" alt="image" src="https://github.com/user-attachments/assets/a6c55374-2a80-422c-b428-4289bc0b5d60" />


9. Смотрим список плагинов
    <img width="1116" height="492" alt="image" src="https://github.com/user-attachments/assets/597964ad-d1fc-46be-a936-e5a93731b696" />



<img width="1125" height="575" alt="image" src="https://github.com/user-attachments/assets/add26ea8-ed12-411e-916b-30df773de10f" />



