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





