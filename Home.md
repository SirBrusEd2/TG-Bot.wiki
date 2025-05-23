# Руководство пользователя "TG-BOT - Диагностический телеграм-бот"

## Содержание
1. [Введение](#введение)
2. [Функциональные возможности](#функциональные-возможности)
3. [Требования к системе](#требования-к-системе)
4. [Глоссарий](#глоссарий)
5. [Инструкция по установке](#инструкция-по-установке)
6. [Кодовые примеры](#кодовые-примеры)
7. [Заключение](#заключение)

## Введение
TG-BOT — это Java-приложение, представляющее собой диагностический телеграм-бот, разработанный с использованием библиотеки Telegram Bots API. Бот позволяет пользователям проходить диагностические тесты и получать соответствующие диагнозы, взаимодействуя с ботом в Telegram.

## Функциональные возможности
- Проведение диагностических тестов:
  - Ответы на вопросы и получение диагноза
  - Интерфейс с интерактивным взаимодействием
- Управление вопросами:
  - Загрузка вопросов из файла или базы данных
- Поддержка нескольких тестов и сессий пользователей:
  - Запоминание прогресса тестирования

Основные элементы:
- Вопросы и ответы
- Интерактивная лента сообщений
- Конфигурация тестов

## Требования к системе
- Java 11 или новее
- Библиотека Telegram Bots API

## Глоссарий
### Telegram Bots API
Библиотека для создания ботов в Telegram, обеспечивающая доступ к методам и структуре API.

### DAO (Data Access Object)
Паттерн проектирования, который предоставляет абстрактный интерфейс для работы с различными источниками данных.

### MVC 
Архитектурный паттерн Model-View-Controller, разделяющий приложение на три компонента: модель данных, интерфейс и логику управления.

## Инструкция по установке
1. Убедитесь, что у вас установлена Java 11 или новее.
2. Клонируйте репозиторий проекта:
   ```bash
   git clone https://github.com/ваш-аккаунт/TG-BOT.git

3. Откройте проект в вашей IDE (например, IntelliJ IDEA или Eclipse).
4. Добавьте библиотеки зависимостей в ваш проект (используйте Maven, Gradle или скачайте JAR файлы).
5. Настройте токен бота в конфигурационных файлах.

## Кодовые примеры

### Пример класса бота

package org.example.bot;

import org.example.service.TestConfigLoader;
import org.example.model.DiagnosisSession;
import org.example.model.DiagnosticQuestion;
import org.example.model.DiagnosticTest;
import org.telegram.telegrambots.bots.TelegramLongPollingBot;
import org.telegram.telegrambots.meta.api.methods.send.SendMessage;
import org.telegram.telegrambots.meta.api.objects.Update;

public class TGBot extends TelegramLongPollingBot {
    // Реализация методов бота
}

### Пример использования DAO

package org.example.dao;

import org.example.model.DiagnosticQuestion;

import java.util.List;

public interface QuestionDao {
    void addQuestion(DiagnosticQuestion question);
    void updateQuestion(DiagnosticQuestion question);
    void deleteQuestion(DiagnosticQuestion question);
    List<DiagnosticQuestion> getAllQuestions();
}

## Заключение
TG-BOT предоставляет мощный инструмент для взаимодействия с пользователями и проведения диагностических тестов в Telegram. Использование паттернов проектирования и модульной архитектуры делает его гибким и расширяемым для будущих улучшений.
