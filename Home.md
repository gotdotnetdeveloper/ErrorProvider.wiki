- depend of  GalaSoft.MvvmLight 

/*
1) атачим к вьюмоделе флует-валидаторы
Ерорпровайдер бросаем на верстку (<ErrorProvider>)
биндим на его свойства 
HasError, ErrorMessage из view-model

class ErrorProvider : AdornerDecorator
*/

Делаем ErrorProvider для WPF, по принципу  ErrorProvider из Win-forms:
В верстке, внутри него контролируем wpf контролы.
<ErrorProvider>
<ErrorProvider />