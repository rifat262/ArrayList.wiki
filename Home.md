# 1 ArrayList. Что это такое?
### К счастью, создатели Java прекрасно знают о преимуществах и недостатках массивов, и поэтому создали очень интересную структуру данных под названием ArrayList. Если говорить максимально просто, то список ArrayList — это “прокачанный” массив с большим количеством новых возможностей. Создается он очень просто: 
## ArrayList cats = new ArrayList();
### Теперь мы создали список для хранения объектов Cat. Обрати внимание: мы не указываем размер ArrayList’a, поскольку он является автоматически расширяемым. Как такое возможно? Легко. Ты удивишься, но в основе ArrayList’a лежит самый обыкновенный массив :) Да, внутри у него находится массив, в котором и хранятся наши элементы. Но у ArrayList’a есть специальный механизм по работе с ним: 
## •	Когда этот внутренний массив заполняется, ArrayList создает внутри себя новый массив. Его размер = (размер старого массива * 1,5) +1.


## •	Все данные копируются из старого массива в новый


## •	Старый массив удаляется сборщиком мусора.
# 2 Что такое java collections? Для чего он нужен. 
### “Коллекции” — общее название для нескольких структур данных в Java. Данные можно хранить многими разными способами. Мы пока изучили только класс ArrayList, где данные хранятся в массиве. С остальными коллекциями мы познакомимся позднее. Сейчас достаточно понимать что класс Collections рассчитан на работу не только с ArrayList, но и с другими видами коллекций (отсюда, собственно, и его название). Итак, какие же задачи при работе с ArrayList позволяет решить класс Collections? Первое и самое очевидное — сортировка. В лекции о массивах мы рассматривали пример с числами, а теперь рассмотрим пример со строками. Для сортировки содержимого коллекций в классе Collections реализован метод sort(): 
public class Main {

   public static void main(java.lang.String[] args) {

       String mercury = new String("Меркурий");
       String venus = new String("Венера");
       String earth = new String("Земля");
       String mars = new String("Марс");
       String jupiter = new String("Юпитер");
       String saturn = new String("Сатурн");
       String uranus = new String("Уран");
       String neptune = new String("Нептун");

       ArrayList<String> solarSystem = new ArrayList<>(Arrays.asList(mercury, venus, earth, mars,
               jupiter, saturn, uranus, neptune));
       Collections.sort(solarSystem);
       System.out.println(solarSystem);

   }
}
### Вывод: [Венера, Земля, Марс, Меркурий, Нептун, Сатурн, Уран, Юпитер] Строки были отсортированы в алфавитном порядке! Почему именно в алфавитном? В классе String запрограммировано, как именно строки сравниваются между собой (как раз — по алфавиту). Для классов, которые ты будешь создавать сам, можешь реализовать свой механизм сравнения, но об этом мы поговорим в других лекциях. Кроме того, класс Collections позволяет найти минимальный и максимальный элемент в ArrayList. Это делается с помощью методов min() и max(): 
### public static void main(java.lang.String[] args) {

   ### ArrayList<Integer> numbers = new ArrayList<>(Arrays.asList(1,2,3,4,5,6,7));
   ### System.out.println(Collections.max(numbers));
   ### System.out.println(Collections.min(numbers));

### }
### Вывод: 7 1 Это, конечно, гораздо удобнее, чем вручную писать код для прохождения по всем элементам и поискам наибольшего/наименьшего элемента :) Еще один крайне полезный метод — reverse(). Если бы нам нужно было “перевернуть” список, чтобы элементы шли в обратном порядке — как бы мы это делали? Вероятно, написать такой алгоритм самому было бы не так просто :) К счастью, метод reverse() уже это умеет. Например, нам не нравится как метод sort() отсортировал наши планеты в алфавитном порядке, и мы хотим изменить порядок на обратный — от Я до А: 
public class Main {

   public static void main(java.lang.String[] args) {

       String mercury = new String("Меркурий");
       String venus = new String("Венера");
       String earth = new String("Земля");
       String mars = new String("Марс");
       String jupiter = new String("Юпитер");
       String saturn = new String("Сатурн");
       String uranus = new String("Уран");
       String neptune = new String("Нептун");

       ArrayList<String> solarSystem = new ArrayList<>(Arrays.asList(mercury, venus, earth, mars,
               jupiter, saturn, uranus, neptune));
       Collections.sort(solarSystem);
       Collections.reverse(solarSystem);
       System.out.println(solarSystem);

   }
}
### Вывод: [Юпитер, Уран, Сатурн, Нептун, Меркурий, Марс, Земля, Венера] Кстати, мы тут часто говорим о сортировке, порядке элементов и т.д. А что, если задача у нас будет прямо противоположная? Например, мы пытаемся реализовать механизм работы лотереи. Мы добавили в барабан 100 чисел, которые по одному должны появляться на экране. Кто из участников первым зачеркнет все числа на своем билете — побеждает. Реализовать такой механизм очень легко с помощью метода shuffle(): 
public class Main {

   public static void main(java.lang.String[] args) {

       ArrayList<Integer> lottery = new ArrayList<>(100);
       for (int i = 1; i <= 100; i++) {

           lottery.add(i);//добавляем в барабан числа от 1 до 100
       }

       Collections.shuffle(lottery);//перемешиваем
       System.out.println("Внимание! Из барабана появляются первые 10 чисел!");
       for (int i = 0; i < 10; i++) {

           System.out.println(lottery.get(i));
       }

   }
}
### Вывод: Внимание! Из барабана появляются первые 10 чисел! 32 61 4 81 25 8 66 35 42 71 Вот так просто! Задача решена, а наш кусочек игры написан :) Теперь представим другую ситуацию. Ранее мы создали список solarSystem с перечисленными в нем планетами. И он нас, вроде как, всем устраивает, если бы не одно но: из него можно удалять элементы и добавлять новые! Это явно не то поведение, которое мы ждем: Солнечная система в нашей программе должна быть в неизменном состоянии. В классе Collections есть очень интересный метод — unmodifiableList(). Он создает из переданного списка его неизменяемый вариант. В него нельзя будет ни добавить, ни удалить элемент. В случае со списком планет Солнечной системы это именно то, что нам нужно! 
public class Main {

   public static void main(java.lang.String[] args) {

       String mercury = new String("Меркурий");
       String venus = new String("Венера");
       String earth = new String("Земля");
       String mars = new String("Марс");
       String jupiter = new String("Юпитер");
       String saturn = new String("Сатурн");
       String uranus = new String("Уран");
       String neptune = new String("Нептун");

       List<String> solarSystem = Collections.unmodifiableList(new ArrayList<>(Arrays.asList(mercury, venus, earth, mars,
               jupiter, saturn, uranus, neptune)));
       solarSystem.add("Плутон");//попробуем добавить новый элемент
   }
}
### Exception in thread "main" java.lang.UnsupportedOperationException at java.util.Collections$UnmodifiableCollection.add(Collections.java:1075) at Main.main(Main.java:21) ### Ошибка в solarSystem теперь нельзя ничего добавлять! Единственное, на что в данном случае нужно обратить внимание — тип переменной должен быть List<>, а не ArrayList<> (данный метод возвращает объект именно такого типа, общего для всех видов списков). Еще одна рядовая ситуация, которая может произойти во время работы — программист добавил элементы в неправильном порядке. Если такое произошло, и Меркурий и Нептун неожиданно поменялись местами — исправить эту оплошность нам поможет метод swap(): 
public class Main {

   public static void main(java.lang.String[] args) {

       String mercury = new String("Меркурий");
       String venus = new String("Венера");
       String earth = new String("Земля");
       String mars = new String("Марс");
       String jupiter = new String("Юпитер");
       String saturn = new String("Сатурн");
       String uranus = new String("Уран");
       String neptune = new String("Нептун");

       ArrayList<String> solarSystem = new ArrayList<>(Arrays.asList(neptune, venus, earth, mars
       , jupiter, saturn, uranus, mercury));// неправильный порядок планет
       System.out.println(solarSystem);

       Collections.swap(solarSystem, solarSystem.indexOf(mercury), solarSystem.indexOf(neptune));
       System.out.println(solarSystem);

   }
}
### В метод swap() мы передали наш список, а также индексы двух элементов, которые нужно поменять местами. Обрати внимание: метод работает именно с индексами, а не со ссылками. Поэтому здесь нам понадобился метод ArrayList.indexOf(). Вывод: [Нептун, Венера, Земля, Марс, Юпитер, Сатурн, Уран, Меркурий] [Меркурий, Венера, Земля, Марс, Юпитер, Сатурн, Уран, Нептун] Напоследок познакомимся с очень интересным методом — disjoint(). Он проверяет, есть ли у двух коллекций пересечения, то есть хоть один одинаковый элемент. Если нет — возвращает true, если есть — false. 
public class Main {

   public static void main(java.lang.String[] args) {

       String mercury = new String("Меркурий");
       String venus = new String("Венера");
       String earth = new String("Земля");
       String mars = new String("Марс");
       String jupiter = new String("Юпитер");
       String saturn = new String("Сатурн");
       String uranus = new String("Уран");
       String neptune = new String("Нептун");

       ArrayList<String> solarSystemPart1 = new ArrayList<>(Arrays.asList(mercury, venus, earth, mars));
       ArrayList<String> solarSystemPart2 = new ArrayList<>(Arrays.asList(jupiter, saturn, uranus, neptune));

       System.out.println(Collections.disjoint(solarSystemPart1, solarSystemPart2));

   }
}
### в наших двух списках элементы полностью разные, поэтому программа выводит true. Вот такой интересный и очень полезный класс. Как и Arrays, он выполняет вместо нас много рутинной, черновой работы, позволяя сосредоточиться на других вещах.
# 3 Чем ArrayList лучше массива?
### Вообще, массивы — штука достаточно удобная и как ты уже заметил, с ними можно много чего делать :) Тем не менее, у массивов есть и ряд недостатков.

## Ограниченный размер. Нужно уже на этапе создания массива знать, сколько ячеек он должен содержать. Недооценишь нужное количество — места не хватит. Переоценишь — массив останется полупустым, и это еще полбеды. Ведь получается, ты еще и выделишь под него больший объем памяти, чем нужно.

## У массива нет методов для добавления элементов. Всегда приходится явно указывать индекс ячейки, куда нужно добавить элемент. Если нечаянно указать уже занятую ячейку с каким-то нужным значением, оно перезапишется.

## Нет методов для удаления элемента. Значение можно только “обнулить”.
## А в ArrayList это все есть.
# 4 Итератор
### Одним из ключевых методов интерфейса Collection является метод Iterator<E> iterator(). Он возвращает итератор - то есть объект, реализующий интерфейс Iterator.

### Интерфейс Iterator имеет следующее определение:

public interface Iterator <E>{
     
    E next();
    boolean hasNext();
    void remove();
}
### Реализация интерфейса предполагает, что с помощью вызова метода 
## next() можно получить следующий элемент.
 ## hasNext() можно узнать, есть ли следующий элемент, и не достигнут ли конец коллекции. И если элементы еще имеются, то hasNext() вернет значение true. Метод hasNext() следует вызывать перед методом next(), так как при достижении конца коллекции метод next() выбрасывает исключение NoSuchElementException. 
 ## remove() удаляет текущий элемент, который был получен последним вызовом next().

### Используем итератор для перебора коллекции ArrayList:

import java.util.*;
 
public class Program {
 
    public static void main(String[] args) {
         
        ArrayList<String> states = new ArrayList<String>();
        states.add("Germany");
        states.add("France");
        states.add("Italy");
        states.add("Spain");
         
        Iterator<String> iter = states.iterator();
        while(iter.hasNext()){
         
            System.out.println(iter.next());
        }
    }

### Интерфейс Iterator предоставляет ограниченный функционал. Гораздо больший набор методов предоставляет другой итератор - интерфейс ListIterator. Данный итератор используется классами, реализующими интерфейс List, то есть классами LinkedList, ArrayList и др.

### Интерфейс ListIterator расширяет интерфейс Iterator и определяет ряд дополнительных методов:

## void add(E obj): вставляет объект obj перед элементом, который должен быть возвращен следующим вызовом next()

## boolean hasNext(): возвращает true, если в коллекции имеется следующий элемент, иначе возвращает false

## boolean hasPrevious(): возвращает true, если в коллекции имеется предыдущий элемент, иначе возвращает false

## E next(): возвращает текущий элемент и переходит к следующему, если такого нет, то генерируется исключение NoSuchElementException

## E previous(): возвращает текущий элемент и переходит к предыдущему, если такого нет, то генерируется исключение NoSuchElementException

## int nextIndex(): возвращает индекс следующего элемента. Если такого нет, то возвращается размер списка

## int previousIndex(): возвращает индекс предыдущего элемента. Если такого нет, то возвращается число -1

## void remove(): удаляет текущий элемент из списка. Таким образом, этот метод должен быть вызван после методов next() или ## previous(), иначе будет сгенерировано исключение IlligalStateException

## void set(E obj): присваивает текущему элементу, выбранному вызовом методов next() или previous(), ссылку на объект obj

### Используем ListIterator:

import java.util.*;
 
public class Program {
 
    public static void main(String[] args) {
         
        ArrayList<String> states = new ArrayList<String>();
        states.add("Germany");
        states.add("France");
        states.add("Italy");
        states.add("Spain");
         
        ListIterator<String> listIter = states.listIterator();
         
        while(listIter.hasNext()){
         
            System.out.println(listIter.next());
        }
       
        listIter.set("Португалия");
# 5 Что такое for-each?
For-each — это разновидность цикла for, которая используется, когда нужно обработать все элементы массива или коллекции. “For each” с английского так и переводится — “для каждого”. Собственно, само словосочетание for-each в этом цикле не используется. Его синтаксис следующий: 

for (type itVar : array)
{
    Блок операторов;
}

Где type — тип итерационной переменной (совпадает с типом данных в массиве!), itVar — её имя, array — массив (тут также может быть другая структура данных, какая-нибудь коллекция, например, ArrayList), то есть объект, по которому выполняется цикл. Как вы видите, счётчик в такой конструкции не применяется, итерационная переменная перебирает элементы массива или коллекции, а не значения индекса. 

При выполнении такого цикла, итерационной переменной последовательно присваивается значение каждого элемента массива или коллекции, после чего выполняется указанный блок операторов (или оператор). 
### цикл for-each можно применить к массивам и любым классам, которые реализуют интерфейс java.lang.Iterable. 

Эквивалентом коду выше будет следующий цикл for: 

for (int i=0; i<array.length; i++)
{

    Блок операторов;
}
### Пример использования for-each
Создадим массив из оценок ученика. Затем с помощью for-each распечатаем все оценки, выведем среднюю оценку и найдём максимальную из них. 

public class ForEachTest {

//метод, который распечатывает все оценки
public static void printAllGrades(int[] grades) {
        System.out.print("|");
        for (int num : grades) {

            System.out.print(num + "|");
        }
        System.out.println();
    }

//метод, в котором выводится средняя оценка

public static double midGrade(int[] numbers) {
        int grade = 0;

        for (int num : numbers) {
            grade = num + grade;
        }
        return ((double) grade / numbers.length);

    }
//метод в котором вычисляется лучшая (максимальная) оценка
    public static int bestGrade(int[] numbers) {
        int maxGrade = numbers[0];

        for (int num : numbers) {
            if (num > maxGrade) {
                maxGrade = num;
            }
        }
        return maxGrade;
    }

public static void main(String[] args) {

//массив оценок
int[] grades = {5, 10, 7, 8, 9, 9, 10, 12};


  int highest_marks = bestGrade(grades);
        System.out.print("All the grades: ");
        printAllGrades(grades);
        System.out.println("The highest grade is " + highest_marks);
        System.out.println("The average grade is " + midGrade(grades));
    }

}

### Вывод программы: 

All the grades: |5|10|7|8|9|9|10|12|
The highest grade is 12
The average grade is 8.75

 ### как бы выглядел метод распечатывания всех оценок, выполненный с помощью обычного цикла for: 

public static void printAllGrades(int[] grades) {
        System.out.print("|");
        for (int i = 0; i < grades.length; i++) {

            System.out.print(grades[i] + "|");
        }
        System.out.println();
    }

Если вызвать этот метод из метода main, мы получим результат: 

All the grades: |5|10|7|8|9|9|10|12|
### Пример использования цикла for-each с коллекциями
Создадим коллекцию из имён и выведем все имена на экран. 

List<String> names = new ArrayList<>();
        names.add("Snoopy");
        names.add("Charlie");
        names.add("Linus");
        names.add("Shroeder");
        names.add("Woodstock");

        for(String name : names){
            System.out.println(name);
        }
### Ограничения цикла for-each
Компактная форма for-each считается более читаемой, чем for, и правилом хорошего тона считается использовать именно for-each там, где это можно сделать. Однако for-each — менее универсальная конструкция, чем обычный for. Приведём несколько простых случаев, где воспользоваться for-each не получится вовсе или получится, но с трудом. 
Если вы хотите пройти по циклу с конца в начало. То есть прямого for-each аналога следующему коду нет:

for (int i= array.length-1; i>0; i--)
{
      System.out.println(array[i]);
}
### For-each не подходит, если вы хотите внести изменения в массив. Например, не получится организовать сортировку массива, не меняя его элементы местами. Или вот, в следующем коде изменится не элемент массива, а только итерационная переменная:

for (int itVar : array)
{
    itVar = itVar++;
}
# 6 Методы ArrayList.
## Метод add()
Метод add() самый популярный и не требует особых объяснений. Только не забывайте, что существует перегруженная версия метода, позволяющая вставлять элемент в нужную позицию.


### cats.add(2, new Cat("Рыжик"));
Следует быть осторожным, чтобы ненароком не вставить в несуществующую позицию. По возможности, избегайте операций вставки в середину коллекции. Ведь системе приходится заново пересчитывать индексы элементов.

## Методы ensureCapacity() и trimToSize()
Если заранее известно, сколько элементов следует хранить, то перед заполнением массива вызовите метод ensureCapacity():


### mCatNames.ensureCapacity(100);
Первоначальную ёмкость можно задать и в конструкторе в качестве параметра.


### ArrayList<String> mCatNames = new ArrayList<>(100);
Если вы уверены, что списочный массив будет иметь постоянный размер, то можете использовать метод trimToSize(). Это может способствовать рациональному использованию памяти.

## Метод indexOf()
Предположим, мы внимательно следим за Рыжиком. Когда он был последним, то его легко было вычислить. Зная размер массива, мы вычитали единицу и получали к нему доступ. Но потом мы стали добавлять в массив других котов и уже не сможем понять, где теперь наш Рыжик. Но выход всегда есть. Существует метод indexOf(), который ищет подходящий элемент и выводит его индекс.


### int index = mCatNames.indexOf("Рыжик");

### // выводим имя кота и его номер в массиве
### mInfoTextView.setText("Рыжик числится под номером " + index);
Не забываем, что отсчёт массива идёт с 0, если индекс равен 2, значит он является третим в массиве.

## Просмотр всех элементов через цикл
Чтобы вывести всех усатых-полосатых на чистую воду, используем цикл for:


### String catName = "";
### for (int i = 0; i < mCatNames.size(); i++) {
    ### catName = catName + mCatNames.get(i) + " ";
### }

### mInfoTextView.setText("Все коты: " + catName);
Или укороченная запись:


### String catName = "";
### for (String name : mCatNames) {
    ### catName = catName + name + " ";
### }

### mInfoTextView.setText("Все коты: " + catName);
### Метод contains()
## Чтобы узнать, есть в массиве какой-либо элемент, можно воспользоваться методом contains(), который вернёт true или false:


### mInfoTextView.setText(mCatNames.contains("Бобик") + "");
Понятно, что в нашем массиве никаких бобиков и барбосов быть не может, поэтому появится надпись false.

## Метод remove() - удаление элемента
Для удаления элемента из массива используется метод remove(). Можно удалять по индексу или по объекту:


### mCatNames.remove(0); // удаляем по индексу
### mCatNames.remove("Васька"); // удаляем по объекту
Элементы, следующие после удалённого элемента, сдвигаются влево, а размер списочного массива уменьшается на единицу.

### Метод removeAll() удаляет сразу все элементы. Но лучше использовать метод clear().

### Метод removeIf() - удаление элемента по предикату 
Раньше, если нужно было удалить элемент из списка по условию, приходилось проходить в цикле по всем элементам и сравнивать их с условием. В Java 8 появился новый метод removeIf(), позволяющий упростить код. Метод использует предикат - вы указываете условие, если оно выполняется, то происходит удаление элемента из списка.


### ArrayList<Integer> numList = new ArrayList<>();

### numList.add(51);
### numList.add(14);
### numList.add(11);
### numList.add(12);
### numList.add(31);
### numList.add(21);

### System.out.println("Оригинал: " + numList.toString());
### // удаляем элементы, которые больше 10 и меньше 20
### numList.removeIf(i -> (i > 10 && i < 20));

### System.out.println("Новый список: " + numList.toString());

### // Оригинал: [51, 14, 11, 12, 31, 21]
### // Новый список: [51, 31, 21]
## Метод set() - замена элемента
Чтобы заменить элемент в массиве, нужно использовать метод set() с указанием индекса и новым значением. Предположим, вы обнаружили, что у вас не кот Мурзик, а кошка Мурка. Нет проблем.


### mCatNames.add("Васька");
### mCatNames.add("Мурзик");
### mCatNames.add("Рыжик");

### mCatNames.set(1, "Мурка");

### mInfoTextView.setText(mCatNames.get(1) + "");
## Метод clear() - очистка массива
Для очистки массива используется метод clear():


### mCatNames.clear();
Метод работает гораздо быстрее похожего метода removeAll().

## Метод toArray() - конвертируем в обычный массив
Также можно сконвертировать из нашего списка в обычный массив и выполнить другие операции. Читайте документацию.


### ArrayList<String> days = new ArrayList<>();

### days.add("Monday");
### days.add("Tuesday");
### days.add("Wednesday");
### days.add("Thursday");
### days.add("Friday");
### days.add("Saturday");
### days.add("Sunday");

### String[] daysArray = days.toArray(new String[days.size()]);

### System.out.println("Массив: " + Arrays.toString(daysArray));
Конвертация в массив может понадобится для ускорения некоторых операций, передачи массива в качестве параметра методам, которые требуют именно массив и другие причины.