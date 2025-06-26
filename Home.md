Welcome to the NewUmlReposit wiki!

Документация по MainWindow.xaml.cs
Основные переменные:
private List<UmlElement> _umlElements = new List<UmlElement>();

Список всех добавленных пользователем UML-элементов:
private FrameworkElement _selectedElement;

Текущий выделенный элемент:
private DeleteAdorner _deleteAdorner;
private ResizeAdorner _resizeAdorner;

Объекты для отображения кнопки удаления и маркеров изменения размера:
private Point _startPoint;
private Point _dragStartPosition;
private bool _isDragging;

Конструктор MainWindow()

public MainWindow()
{
    InitializeComponent();
    DrawingCanvas.MouseLeftButtonDown += Canvas_MouseLeftButtonDown;
    DrawingCanvas.MouseMove += Canvas_MouseMove;
    DrawingCanvas.MouseLeftButtonUp += Canvas_MouseLeftButtonUp;
}

обработчик: ToolButton_Click

private void ToolButton_Click(object sender, RoutedEventArgs e)

Получает тип элемента через Tag кнопки.

Создаёт элемент через CreateUmlElement.

Подписывает события клика и двойного клика.

Устанавливает позицию по умолчанию (100, 100).

Добавляет элемент на холст и в список _umlElements.

Метод: CreateUmlElement(string toolType)

Фабричный метод для создания UML-элементов разных типов.

private UmlElement CreateUmlElement(string toolType)

Возвращает объект UmlElement нужного типа:

"Human" – актор
"Oval" – овал (вариант использования)
"Rectangle" – прямоугольник (класс)
"Diamond" – ромб (решение)
"Arrow" – стрелка (связь)
"DiamondArrow" – ромб со стрелкой (агрегация)

Функции создания фигур
Каждый из следующих методов создаёт соответствующую фигуру:
![image](https://github.com/user-attachments/assets/2ef04009-3a1e-4223-9e6f-5cf612574284)

Обработка событий мыши
Element_MouseLeftButtonDown(...)
Обрабатывает клик по элементу:

Выделяет его.
Запускает перетаскивание.
Если это двойной клик по тексту — запускает редактирование.

private void Element_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
StartDrag(...) / Canvas_MouseMove(...) / Canvas_MouseLeftButtonUp(...)
Логика перетаскивания элементов по холсту.

StartDrag – сохраняет начальную позицию курсора.
Canvas_MouseMove – двигает элемент, если зажата левая кнопка мыши.
Canvas_MouseLeftButtonUp – завершает перетаскивание.

Выделение элемента
SelectElement(FrameworkElement element)
Выделяет элемент синей тенью и показывает маркеры удаления и изменения размера.
private void SelectElement(FrameworkElement element)
Убирает выделение с предыдущего элемента.
Добавляет эффект тени.
Добавляет аддоны (удаление и изменение размера).

Удаление элемента
Класс: DeleteAdorner
Отображает кнопку удаления "✕" в углу выделенного элемента.

При нажатии удаляет элемент из родительского контейнера.
Использует AdornerLayer для отрисовки поверх элемента.

Изменение размера
Класс: ResizeAdorner
Добавляет четыре маркера изменения размера (по углам) с помощью Thumb.

Обработчики DragDelta:
![image](https://github.com/user-attachments/assets/43434ae7-fba0-4d08-882c-78964d6721b1)

Редактирование текста
StartTextEditing(UmlElement umlElement)
Заменяет TextBlock на TextBox для редактирования текста.
private void StartTextEditing(UmlElement umlElement)
Создаёт поле ввода.
Переносит стили из оригинального TextBlock.
Подписывает обработчики Enter и LostFocus.
EndTextEditing(UmlElement umlElement, TextBox textBox)
Завершает редактирование:

Сохраняет новое значение.
Возвращает TextBlock обратно.

Удаление через клавишу Delete
OnKeyDown(KeyEventArgs e)
Если нажата клавиша Delete и есть выделенный элемент — удаляет его.
protected override void OnKeyDown(KeyEventArgs e)
Удаляет из DrawingCanvas.Children.
Убирает из списка _umlElements.
Снимает выделение.



Документация по MainWindow.xaml
1. Объявление окна и пространств имён
<Window x:Class="UmlEditor.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:UmlEditor"
        mc:Ignorable="d"
        Title="UML Editor" Height="600" Width="800">
x:Class - указывает класс C#, связанный с этим XAML

xmlns - пространства имён для XAML, включая основные WPF, XAML, Blend и локальное

Title, Height, Width - задают параметры окна

2. Основная разметка Grid
xml
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto"/>
        <ColumnDefinition Width="*"/>
    </Grid.ColumnDefinitions>
Создаёт сетку с двумя колонками:

Первая колонка (Auto) - для панели инструментов

Вторая колонка (*) - для холста рисования (занимает всё оставшееся пространство)

3. Панель инструментов (Toolbox)
xml
<Border Grid.Column="0" Width="80" Background="#f0f0f0" BorderBrush="Gray" BorderThickness="0,0,1,0">
    <StackPanel>
        <TextBlock Text="UML Tools" FontWeight="Bold" Margin="5" HorizontalAlignment="Center"/>
Border - контейнер для панели инструментов с серым фоном и правой границей

StackPanel - вертикальное расположение элементов

TextBlock - заголовок панели инструментов

4. Кнопки инструментов
Каждая кнопка:

Имеет x:Name для доступа из кода

Содержит ToolTip с описанием

Использует Click="ToolButton_Click" для обработки нажатия

Содержит Tag для идентификации типа инструмента

Визуально представлена соответствующим UML-элементом

Пример кнопки для актора:

xml
<Button x:Name="HumanButton" ToolTip="Actor" Click="ToolButton_Click" Tag="Human" Margin="5">
    <Canvas Width="40" Height="60">
        <!-- Визуализация человечка -->
    </Canvas>
</Button>
5. Холст для рисования
xml
<Canvas x:Name="DrawingCanvas" Grid.Column="1" Background="White"
        MouseLeftButtonDown="Canvas_MouseLeftButtonDown"
        MouseMove="Canvas_MouseMove"
        MouseLeftButtonUp="Canvas_MouseLeftButtonUp">
</Canvas>
Основная область для рисования UML-диаграмм

Обработчики событий мыши для взаимодействия с элементами

6. Ресурсы окна
xml
<Window.Resources>
    <Style x:Key="DeleteAdornerStyle" TargetType="Button">
        <!-- Стиль для кнопки удаления -->
    </Style>
</Window.Resources>
Стиль для кнопки удаления элементов (красный крестик)

UmlGroupManager.cs
Этот файл управляет группами UML-элементов. Вот его основные функции:

1. Управление выделенными элементами
private List<UIElement> selectedElements = new List<UIElement>();
Хранит список выделенных элементов

2. Добавление/удаление элементов из группы
public void AddToGroup(UIElement element)
{
    if (!selectedElements.Contains(element))
    {
        selectedElements.Add(element);
        // Добавление визуальных эффектов выделения
    }
}

public void RemoveFromGroup(UIElement element)
{
    if (selectedElements.Contains(element))
    {
        selectedElements.Remove(element);
        // Удаление визуальных эффектов выделения
    }
}

3. Очистка группы
public void ClearGroup()
{
    foreach (var element in selectedElements)
    {
        // Удаление визуальных эффектов выделения
    }
    selectedElements.Clear();
}

4. Перемещение группы
public void MoveGroup(double offsetX, double offsetY)
{
    foreach (var element in selectedElements)
    {
        Canvas.SetLeft(element, Canvas.GetLeft(element) + offsetX);
        Canvas.SetTop(element, Canvas.GetTop(element) + offsetY);
    }
}

5. Удаление группы
public void DeleteGroup(Canvas canvas)
{
    foreach (var element in selectedElements.ToList())
    {
        canvas.Children.Remove(element);
    }
    selectedElements.Clear();
}

6. Проверка принадлежности к группе
public bool IsInGroup(UIElement element)
{
    return selectedElements.Contains(element);
}


Документация для UMLGroupManager.cs
Класс UmlGroupManager отвечает за:

Управление группами UML-элементов
Выделение элементов для группировки
Создание и разгруппировку элементов
Визуальное выделение выбранных элементов

1. Поля класса
_drawingCanvas - холст для рисования UML-элементов
_allElements - список всех элементов на холсте
_selectedForGroup - элементы, выбранные для группировки
_currentSelectedElement - текущий выбранный элемент

2. Свойства
CanGroup - можно ли создать группу (нужно минимум 2 элемента)
CanUngroup - можно ли разгруппировать текущий элемент (должен быть группой)

3. Вложенный класс UmlElement
Container - контейнер Grid для элемента

Visual - визуальное представление элемента

TextBlock - текстовое описание элемента

Type - тип элемента ("Human", "Oval", "Group" и т.д.)

Text - текст элемента

IsGroup - является ли элемент группой

Children - дочерние элементы (для групп)

4. Основные методы
SelectForGroup
Добавляет/удаляет элемент из списка для группировки
Визуально выделяет элемент зеленой рамкой

UpdateSelection
Обновляет текущий выбранный элемент

CreateGroup
Создает группу из выбранных элементов
Рассчитывает общие границы группы
Переносит элементы в новый контейнер группы
Добавляет текстовую метку группы
Обновляет списки элементов

UngroupSelected
Разбирает группу на отдельные элементы
Восстанавливает элементы на холсте с правильными координатами
Удаляет контейнер группы

5. Вспомогательные методы
CalculateGroupBounds
Вычисляет общие границы для группы элементов
Возвращает прямоугольник, содержащий все выбранные элементы

HighlightElement
Добавляет/удаляет рамку выделения вокруг элемента
Используется для визуального обозначения выбранных элементов

ResetGroupSelection
Снимает выделение со всех элементов
Очищает список выбранных для группировки элементов


Принцип работы
Пользователь выбирает элементы для группировки (выделяются зеленым)

При наличии 2+ элементов становится доступно создание группы

Группа создается как новый контейнер, содержащий выбранные элементы

Группу можно разобрать на отдельные элементы

Все изменения синхронизируются с основным списком элементов и холстом

Этот класс обеспечивает удобное управление сложными UML-диаграммами, позволяя объединять связанные элементы в логические группы.

Ручное тестирование:
![image](https://github.com/user-attachments/assets/3d72164c-6267-4644-9f6e-c12b6353d3c2)
