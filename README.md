using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.Globalization;
using System.IO;
using System.Linq;

// Перечисления
public enum CharacterType
{
    Warrior,
    Mage,
    Archer
}

public enum ItemType
{
    Weapon,
    Potion,
    Armor
}

public enum Rarity
{
    Common,
    Uncommon,
    Rare,
    Epic,
    Legendary
}

// Структура для координат
public struct Coordinates
{
    [Range(-100, 100, ErrorMessage = "X должен быть от -100 до 100")]
    public float X { get; set; }

    [Range(-200, 200, ErrorMessage = "Y должен быть от -200 до 200")]
    public int Y { get; set; }

    public override string ToString() => $"({X}, {Y})";
}

// Класс предмета
public class GameItem : IEquatable<GameItem>
{
    // Автоматически генерируемое поле
    public Guid Id { get; private set; }

    // Строковые поля
    [Required(ErrorMessage = "Название предмета обязательно")]
    [StringLength(50, MinimumLength = 1, ErrorMessage = "Название должно быть от 1 до 50 символов")]
    public string Name { get; set; }

    public string Description { get; set; }

    // Числовые поля с ограничениями
    [Range(1, 1000, ErrorMessage = "Сила должна быть от 1 до 1000")]
    public int Power { get; set; }

    [Range(0.1, 100.0, ErrorMessage = "Вес должен быть от 0.1 до 100.0")]
    public double Weight { get; set; }

    [Range(1, 10000, ErrorMessage = "Стоимость должна быть от 1 до 10000")]
    public decimal Value { get; set; }

    // Поля enum
    public ItemType Type { get; set; }
    public Rarity Rarity { get; set; }

    // Поле структуры
    public Coordinates Location { get; set; }

    // Автоматически генерируемое поле
    public DateTime CreationDate { get; private set; }

    public GameItem()
    {
        Id = Guid.NewGuid();
        CreationDate = DateTime.Now;
    }

    public override string ToString()
    {
        return $"{Name} [{Rarity} {Type}] Сила: {Power}, Стоимость: {Value}, Вес: {Weight}";
    }

    public override bool Equals(object obj) => Equals(obj as GameItem);
    public bool Equals(GameItem other) => other != null && Id == other.Id;
    public override int GetHashCode() => Id.GetHashCode();
}

// Основной класс для хранения в коллекции
public class RPGCharacter : IEquatable<RPGCharacter>
{
    // Автоматически генерируемое поле
    public int Id { get; private set; }

    // Строковые поля
    [Required(ErrorMessage = "Имя персонажа обязательно")]
    [StringLength(30, MinimumLength = 2, ErrorMessage = "Имя должно быть от 2 до 30 символов")]
    public string Name { get; set; }

    public string Biography { get; set; }

    // Числовые поля с ограничениями
    [Range(1, 100, ErrorMessage = "Уровень должен быть от 1 до 100")]
    public int Level { get; set; }

    [Range(1, 1000, ErrorMessage = "Здоровье должно быть от 1 до 1000")]
    public int Health { get; set; }

    [Range(0, 500, ErrorMessage = "Мана должна быть от 0 до 500")]
    public int Mana { get; set; }

    [Range(1, 100, ErrorMessage = "Атака должна быть от 1 до 100")]
    public int AttackPower { get; set; }

    [Range(0, 50, ErrorMessage = "Защита должна быть от 0 до 50")]
    public int Defense { get; set; }

    [Range(0.0, 100.0, ErrorMessage = "Опыт должен быть от 0 до 100")]
    public double Experience { get; set; }

    // Поля enum
    public CharacterType Class { get; set; }
    public Rarity Rarity { get; set; }

    // Поле структуры
    public Coordinates Position { get; set; }

    // Поле другого класса
    public GameItem EquippedItem { get; set; }

    // Автоматически генерируемое поле
    public DateTime CreationDate { get; private set; }

    private static int _nextId = 1;

    public RPGCharacter()
    {
        Id = _nextId++;
        CreationDate = DateTime.Now;
        Health = 100;
        Mana = 50;
        Level = 1;
        AttackPower = 10;
        Defense = 5;
    }

    public string GetStatus()
    {
        return $"{Name} (Ур. {Level} {Class}) Здоровье: {Health}/{100 + Level * 10} Мана: {Mana}";
    }

    public override string ToString()
    {
        string itemInfo = EquippedItem != null ? $"Предмет: {EquippedItem.Name}" : "Нет предмета";
        return $"ID: {Id} | {GetStatus()} | {itemInfo} | Позиция: {Position} | Создан: {CreationDate:yyyy-MM-dd}";
    }

    public override bool Equals(object obj) => Equals(obj as RPGCharacter);
    public bool Equals(RPGCharacter other) => other != null && Id == other.Id;
    public override int GetHashCode() => Id.GetHashCode();
}

// Основной менеджер коллекции
public class RPGCollectionManager
{
    private List<RPGCharacter> characters;
    private string dataFile;
    private DateTime initializationDate;

    public RPGCollectionManager(string fileName)
    {
        characters = new List<RPGCharacter>();
        dataFile = fileName;
        initializationDate = DateTime.Now;
        LoadCollection();
    }

    // Загрузка коллекции из CSV файла
    private void LoadCollection()
    {
        try
        {
            if (!File.Exists(dataFile))
            {
                Console.WriteLine($"Файл {dataFile} не найден. Начинаем с пустой коллекции.");
                return;
            }

            using (var reader = new StreamReader(dataFile))
            {
                // Пропускаем заголовок
                reader.ReadLine();

                string line;
                while ((line = reader.ReadLine()) != null)
                {
                    try
                    {
                        var character = ParseCsvLine(line);
                        if (character != null)
                        {
                            characters.Add(character);
                        }
                    }
                    catch (Exception ex)
                    {
                        Console.WriteLine($"Ошибка парсинга строки: {line}. Ошибка: {ex.Message}");
                    }
                }
            }

            Console.WriteLine($"Загружено {characters.Count} персонажей из {dataFile}");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Ошибка загрузки коллекции: {ex.Message}");
        }
    }

    // Сохранение коллекции в CSV файл
    public void SaveCollection()
    {
        try
        {
            using (var writer = new StreamWriter(dataFile))
            {
                // Заголовок CSV
                writer.WriteLine("Id,Name,Biography,Level,Health,Mana,AttackPower,Defense,Experience,Class,Rarity,PositionX,PositionY,ItemName,ItemPower,ItemValue");

                foreach (var character in characters)
                {
                    writer.WriteLine(ToCsvLine(character));
                }
            }

            Console.WriteLine($"Коллекция сохранена в {dataFile}");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Ошибка сохранения коллекции: {ex.Message}");
        }
    }

    private RPGCharacter ParseCsvLine(string line)
    {
        var parts = line.Split(',');
        if (parts.Length < 15) return null;

        return new RPGCharacter
        {
            Name = parts[1],
            Biography = parts[2],
            Level = int.Parse(parts[3]),
            Health = int.Parse(parts[4]),
            Mana = int.Parse(parts[5]),
            AttackPower = int.Parse(parts[6]),
            Defense = int.Parse(parts[7]),
            Experience = double.Parse(parts[8], CultureInfo.InvariantCulture),
            Class = (CharacterType)Enum.Parse(typeof(CharacterType), parts[9]),
            Rarity = (Rarity)Enum.Parse(typeof(Rarity), parts[10]),
            Position = new Coordinates
            {
                X = float.Parse(parts[11], CultureInfo.InvariantCulture),
                Y = int.Parse(parts[12])
            },
            EquippedItem = string.IsNullOrEmpty(parts[13]) ? null : new GameItem
            {
                Name = parts[13],
                Power = int.Parse(parts[14]),
                Value = decimal.Parse(parts[15])
            }
        };
    }

    private string ToCsvLine(RPGCharacter character)
    {
        return $"{character.Id}," +
               $"{character.Name}," +
               $"{character.Biography}," +
               $"{character.Level}," +
               $"{character.Health}," +
               $"{character.Mana}," +
               $"{character.AttackPower}," +
               $"{character.Defense}," +
               $"{character.Experience.ToString(CultureInfo.InvariantCulture)}," +
               $"{character.Class}," +
               $"{character.Rarity}," +
               $"{character.Position.X.ToString(CultureInfo.InvariantCulture)}," +
               $"{character.Position.Y}," +
               $"{(character.EquippedItem?.Name ?? "")}," +
               $"{(character.EquippedItem?.Power ?? 0)}," +
               $"{(character.EquippedItem?.Value ?? 0)}";
    }

    // Команды управления коллекцией
    public void ShowHelp()
    {
        Console.WriteLine("Доступные команды:");
        Console.WriteLine("  help - Показать эту справку");
        Console.WriteLine("  info - Информация о коллекции");
        Console.WriteLine("  show - Показать всех персонажей");
        Console.WriteLine("  insert - Добавить нового персонажа");
        Console.WriteLine("  update id - Обновить персонажа по ID");
        Console.WriteLine("  remove_key id - Удалить персонажа по ID");
        Console.WriteLine("  clear - Очистить коллекцию");
        Console.WriteLine("  save - Сохранить коллекцию в файл");
        Console.WriteLine("  exit - Выйти из программы");
        Console.WriteLine("  print_ascending - Показать персонажей в порядке возрастания");
        Console.WriteLine("  print_descending - Показать персонажей в порядке убывания");
        Console.WriteLine("  sum_level - Сумма всех уровней");
        Console.WriteLine("  average_health - Среднее здоровье");
        Console.WriteLine("  replace_if_lower id - Заменить если новый персонаж имеет меньший уровень");
        Console.WriteLine("  remove_greater_key id - Удалить персонажей с ID больше указанного");
        Console.WriteLine("  remove_lower_key id - Удалить персонажей с ID меньше указанного");
    }

    public void ShowInfo()
    {
        Console.WriteLine($"Тип коллекции: List<RPGCharacter>");
        Console.WriteLine($"Дата инициализации: {initializationDate}");
        Console.WriteLine($"Количество элементов: {characters.Count}");
    }

    public void ShowAll()
    {
        if (characters.Count == 0)
        {
            Console.WriteLine("Коллекция пуста");
            return;
        }

        foreach (var character in characters)
        {
            Console.WriteLine(character);
        }
    }

    public void InsertCharacter()
    {
        try
        {
            var character = ReadCharacterFromConsole();
            if (character != null)
            {
                characters.Add(character);
                Console.WriteLine($"Персонаж '{character.Name}' успешно добавлен (ID: {character.Id})");
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Ошибка добавления персонажа: {ex.Message}");
        }
    }

    public void UpdateCharacter(int id)
    {
        var character = characters.FirstOrDefault(c => c.Id == id);
        if (character == null)
        {
            Console.WriteLine($"Персонаж с ID {id} не найден");
            return;
        }

        try
        {
            Console.WriteLine("Введите новые данные персонажа:");
            var newCharacter = ReadCharacterFromConsole();

            // Сохраняем ID и дату создания
            newCharacter.GetType().GetProperty("Id").SetValue(newCharacter, id);
            newCharacter.GetType().GetProperty("CreationDate").SetValue(newCharacter, character.CreationDate);

            characters.Remove(character);
            characters.Add(newCharacter);
            Console.WriteLine($"Персонаж с ID {id} успешно обновлен");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Ошибка обновления персонажа: {ex.Message}");
        }
    }

    public void RemoveCharacter(int id)
    {
        var character = characters.FirstOrDefault(c => c.Id == id);
        if (character == null)
        {
            Console.WriteLine($"Персонаж с ID {id} не найден");
            return;
        }

        characters.Remove(character);
        Console.WriteLine($"Персонаж с ID {id} успешно удален");
    }

    public void ClearCollection()
    {
        characters.Clear();
        Console.WriteLine("Коллекция очищена");
    }

    // Дополнительные команды по варианту
    public void PrintAscending()
    {
        foreach (var character in characters.OrderBy(c => c.Level))
        {
            Console.WriteLine(character);
        }
    }

    public void PrintDescending()
    {
        foreach (var character in characters.OrderByDescending(c => c.Level))
        {
            Console.WriteLine(character);
        }
    }

    public void SumLevel()
    {
        int sum = characters.Sum(c => c.Level);
        Console.WriteLine($"Сумма всех уровней: {sum}");
    }

    public void AverageHealth()
    {
        if (characters.Count == 0)
        {
            Console.WriteLine("Коллекция пуста");
            return;
        }

        double average = characters.Average(c => c.Health);
        Console.WriteLine($"Среднее здоровье: {average:F2}");
    }

    public void ReplaceIfLower(int id)
    {
        var oldCharacter = characters.FirstOrDefault(c => c.Id == id);
        if (oldCharacter == null)
        {
            Console.WriteLine($"Персонаж с ID {id} не найден");
            return;
        }

        try
        {
            Console.WriteLine("Введите данные нового персонажа:");
            var newCharacter = ReadCharacterFromConsole();

            if (newCharacter.Level < oldCharacter.Level)
            {
                newCharacter.GetType().GetProperty("Id").SetValue(newCharacter, id);
                newCharacter.GetType().GetProperty("CreationDate").SetValue(newCharacter, oldCharacter.CreationDate);

                characters.Remove(oldCharacter);
                characters.Add(newCharacter);
                Console.WriteLine($"Персонаж с ID {id} заменен (новый уровень меньше)");
            }
            else
            {
                Console.WriteLine("Уровень нового персонажа не меньше - замена пропущена");
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Ошибка в replace_if_lower: {ex.Message}");
        }
    }

    public void RemoveGreaterKey(int id)
    {
        int removed = characters.RemoveAll(c => c.Id > id);
        Console.WriteLine($"Удалено {removed} персонажей с ID больше {id}");
    }

    public void RemoveLowerKey(int id)
    {
        int removed = characters.RemoveAll(c => c.Id < id);
        Console.WriteLine($"Удалено {removed} персонажей с ID меньше {id}");
    }

    // Методы ввода с консоли
    private RPGCharacter ReadCharacterFromConsole()
    {
        var character = new RPGCharacter();
        var results = new List<ValidationResult>();

        Console.Write("Имя: ");
        character.Name = ReadRequiredString();

        Console.Write("Биография: ");
        character.Biography = Console.ReadLine() ?? "";

        character.Level = ReadInt("Уровень", 1, 100);
        character.Health = ReadInt("Здоровье", 1, 1000);
        character.Mana = ReadInt("Мана", 0, 500);
        character.AttackPower = ReadInt("Сила атаки", 1, 100);
        character.Defense = ReadInt("Защита", 0, 50);
        character.Experience = ReadDouble("Опыт", 0, 100);

        Console.WriteLine("Доступные классы: " + string.Join(", ", Enum.GetNames(typeof(CharacterType))));
        character.Class = ReadEnum<CharacterType>("Класс");

        Console.WriteLine("Доступные редкости: " + string.Join(", ", Enum.GetNames(typeof(Rarity))));
        character.Rarity = ReadEnum<Rarity>("Редкость");

        Console.WriteLine("Координаты позиции:");
        character.Position = new Coordinates
        {
            X = ReadFloat("X", -100, 100),
            Y = ReadInt("Y", -200, 200)
        };

        Console.Write("Экипировать предмет? (y/n): ");
        if (Console.ReadLine()?.ToLower() == "y")
        {
            character.EquippedItem = ReadItemFromConsole();
        }

        // Валидация
        var context = new ValidationContext(character);
        if (!Validator.TryValidateObject(character, context, results, true))
        {
            foreach (var error in results)
            {
                Console.WriteLine($"Ошибка валидации: {error.ErrorMessage}");
            }
            throw new ValidationException("Валидация персонажа не пройдена");
        }

        return character;
    }

    private GameItem ReadItemFromConsole()
    {
        var item = new GameItem();

        Console.Write("Название предмета: ");
        item.Name = ReadRequiredString();

        Console.Write("Описание предмета: ");
        item.Description = Console.ReadLine() ?? "";

        item.Power = ReadInt("Сила предмета", 1, 1000);
        item.Weight = ReadDouble("Вес предмета", 0.1, 100.0);
        item.Value = ReadDecimal("Стоимость предмета", 1, 10000);

        Console.WriteLine("Доступные типы предметов: " + string.Join(", ", Enum.GetNames(typeof(ItemType))));
        item.Type = ReadEnum<ItemType>("Тип предмета");

        Console.WriteLine("Доступные редкости: " + string.Join(", ", Enum.GetNames(typeof(Rarity))));
        item.Rarity = ReadEnum<Rarity>("Редкость предмета");

        return item;
    }

    // Вспомогательные методы для ввода
    private string ReadRequiredString()
    {
        while (true)
        {
            string input = Console.ReadLine() ?? "";
            if (!string.IsNullOrWhiteSpace(input))
                return input;
            Console.Write("Это поле обязательно. Пожалуйста, введите снова: ");
        }
    }

    private int ReadInt(string fieldName, int min, int max)
    {
        while (true)
        {
            Console.Write($"{fieldName} ({min}-{max}): ");
            if (int.TryParse(Console.ReadLine(), out int result) && result >= min && result <= max)
                return result;
            Console.WriteLine($"Неверный ввод. Пожалуйста, введите целое число от {min} до {max}.");
        }
    }

    private double ReadDouble(string fieldName, double min, double max)
    {
        while (true)
        {
            Console.Write($"{fieldName} ({min}-{max}): ");
            if (double.TryParse(Console.ReadLine(), NumberStyles.Any, CultureInfo.InvariantCulture, out double result) && result >= min && result <= max)
                return result;
            Console.WriteLine($"Неверный ввод. Пожалуйста, введите число от {min} до {max}.");
        }
    }

    private decimal ReadDecimal(string fieldName, decimal min, decimal max)
    {
        while (true)
        {
            Console.Write($"{fieldName} ({min}-{max}): ");
            if (decimal.TryParse(Console.ReadLine(), NumberStyles.Any, CultureInfo.InvariantCulture, out decimal result) && result >= min && result <= max)
                return result;
            Console.WriteLine($"Неверный ввод. Пожалуйста, введите число от {min} до {max}.");
        }
    }

    private float ReadFloat(string fieldName, float min, float max)
    {
        while (true)
        {
            Console.Write($"{fieldName} ({min}-{max}): ");
            if (float.TryParse(Console.ReadLine(), NumberStyles.Any, CultureInfo.InvariantCulture, out float result) && result >= min && result <= max)
                return result;
            Console.WriteLine($"Неверный ввод. Пожалуйста, введите число от {min} до {max}.");
        }
    }

    private T ReadEnum<T>(string fieldName) where T : struct
    {
        while (true)
        {
            Console.Write($"{fieldName}: ");
            string input = Console.ReadLine() ?? "";
            if (Enum.TryParse<T>(input, true, out T result) && Enum.IsDefined(typeof(T), result))
                return result;
            Console.WriteLine($"Неверный {fieldName.ToLower()}. Доступные значения: {string.Join(", ", Enum.GetNames(typeof(T)))}");
        }
    }
}

// Главная программа
class Program
{
    static void Main(string[] args)
    {
        Console.OutputEncoding = System.Text.Encoding.UTF8;

        string dataFile = "characters.csv";

        // Получение имени файла из аргументов или переменной окружения
        if (args.Length > 0)
        {
            dataFile = args[0];
        }
        else
        {
            string envFile = Environment.GetEnvironmentVariable("RPG_DATA_FILE");
            if (!string.IsNullOrEmpty(envFile))
            {
                dataFile = envFile;
            }
        }

        Console.WriteLine($"Используется файл данных: {dataFile}");

        var manager = new RPGCollectionManager(dataFile);

        Console.WriteLine("коллекция RPG");
        Console.WriteLine("Введите 'help' для списка команд");

        // Основной цикл программы
        while (true)
        {
            try
            {
                Console.Write("\n> ");
                string input = Console.ReadLine()?.Trim() ?? "";

                if (string.IsNullOrEmpty(input)) continue;

                var parts = input.Split(' ', StringSplitOptions.RemoveEmptyEntries);
                string command = parts[0].ToLower();

                switch (command)
                {
                    case "help":
                        manager.ShowHelp();
                        break;
                    case "info":
                        manager.ShowInfo();
                        break;
                    case "show":
                        manager.ShowAll();
                        break;
                    case "insert":
                        manager.InsertCharacter();
                        break;
                    case "update":
                        if (parts.Length > 1 && int.TryParse(parts[1], out int updateId))
                            manager.UpdateCharacter(updateId);
                        else
                            Console.WriteLine("Использование: update id");
                        break;
                    case "remove_key":
                        if (parts.Length > 1 && int.TryParse(parts[1], out int removeId))
                            manager.RemoveCharacter(removeId);
                        else
                            Console.WriteLine("Использование: remove_key id");
                        break;
                    case "clear":
                        manager.ClearCollection();
                        break;
                    case "save":
                        manager.SaveCollection();
                        break;
                    case "print_ascending":
                        manager.PrintAscending();
                        break;
                    case "print_descending":
                        manager.PrintDescending();
                        break;
                    case "sum_level":
                        manager.SumLevel();
                        break;
                    case "average_health":
                        manager.AverageHealth();
                        break;
                    case "replace_if_lower":
                        if (parts.Length > 1 && int.TryParse(parts[1], out int replaceId))
                            manager.ReplaceIfLower(replaceId);
                        else
                            Console.WriteLine("Использование: replace_if_lower id");
                        break;
                    case "remove_greater_key":
                        if (parts.Length > 1 && int.TryParse(parts[1], out int greaterId))
                            manager.RemoveGreaterKey(greaterId);
                        else
                            Console.WriteLine("Использование: remove_greater_key id");
                        break;
                    case "remove_lower_key":
                        if (parts.Length > 1 && int.TryParse(parts[1], out int lowerId))
                            manager.RemoveLowerKey(lowerId);
                        else
                            Console.WriteLine("Использование: remove_lower_key id");
                        break;
                    case "exit":
                        Console.WriteLine("Выход из программы...");
                        return;
                    default:
                        Console.WriteLine($"Неизвестная команда: {command}. Введите 'help' для списка команд.");
                        break;
                }
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Ошибка: {ex.Message}");
            }
        }
    }
}
