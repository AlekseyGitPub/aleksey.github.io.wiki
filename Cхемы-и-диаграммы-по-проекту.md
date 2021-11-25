### IDEF0 diagram
#### Контекстная:
![RAMUS_2_1](https://github.com/AlekseyGitPub/aleksey.github.io/blob/main/game/image/01_A0.png)

### На диаграмме изображен процесс создания анкеты-опроса для студентов
#### Дочерняя диаграмма:
![RAMUS_2_2](https://github.com/AlekseyGitPub/aleksey.github.io/blob/main/game/image/02_A0.png)

**A1 - Входить в аккаунт**
Пользователь получает на вход ресурсы (интернет...) и установки приложения (необходимые вводимые данные...) и на их основе выполняет вход в аккаунт.

**А2 - Выбирать лист заметок**
Пользователь получает на вход данные аккаунта и установки приложения и на их основе приложение позволяет выбрать лист с заметками.

**А3 - Создавать заметки**
Пользователь получает на вход данные выбранного листа и установки приложения и на их основе приложение позволяет создать заметку.

### DFD-диаграмма (блок:Входить в аккаунт):
![RAMUS_2_3](https://github.com/AlekseyGitPub/aleksey.github.io/blob/main/game/image/03_A1.png)

### Usecase diagram
![PLANTUML_2](https://github.com/AlekseyGitPub/aleksey.github.io/blob/main/lab2/fL4zIyD069vxl-8bamu5Vu18M-T2DkSZETlGD2UNAmvMQ5Lq4UheAWwkHOm4Q-9VUEyV-SHhItQ796-UZoTFtklbLXexcwOYdoJPXJHoIZAosj2Lw0naD1aPFSlYKvq2EXidLebEtnXzwP512Wc4siJAjA7hLjuiLv7CrRyJKtLkoMeooMXiAKwCYcoYC-7xXaSaSmhuZGlUSCtlU7u5.png)

### DFD-диаграмма (блок:Составлять):
![RAMUS_3_1](https://github.com/AlekseyGitPub/aleksey.github.io/blob/main/lab3/04_A2.png)

### Диаграмма последовательности
![PLANTUML_3_1](https://github.com/AlekseyGitPub/aleksey.github.io/blob/main/lab3/VL91JiD03BplAwpUym4EgBm4BII7Ig69aWqIjpOSwG4g92u8lh113Qee2L_m_eYnrT2YI3rircjxPknHfgMpXQjkKcElNLRGX5-vvGvdmv_SXWM59M_3CjH8VOU72TcIgZ8fp5LMpMDRt06oHgs9-2SiUCixxe441-9MsssUcsJkPavwd_ZvZFWHvI_Gr-or9RRE_klvorwagJ4YID6v.png)

**Менеджер системы выполняет составление анкеты через веб-приложение.**

[Код PLANTUML](lab3/UML.txt)


### ER-диаграмма
![PLANTUML_3_2](https://github.com/AlekseyGitPub/aleksey.github.io/blob/main/lab3/JL2xJiCm59thhx0w8lKF64hBmiW2iqaCjUh4rRKZ1a1gosCfKYKM-8nGjI9KVVp2zHznKpSXYwrxxZd7vxXhdG2N9PhPeKf70aJ28osivG-irHFHy0vCbiPzemtmwu5oahNE0CnzG7gQA4Gq44jeGa-C1Pk-IHqOVP7U6YuiR-CNRlqBxlmODvZxDonmXrl2PlZBSK-BAG7hTgK_5qu4.png)

Вопрос является записью Базы данных, которая относится к Информационным потокам, и состоит из: Инструкций, вариантов ответа, время и даты.

[Код PLANTUML ER-диаграммы](lab3/UML2.txt)