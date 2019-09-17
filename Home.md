- depend of  GalaSoft.MvvmLight 

/*
1) атачим к вьюмоделе флует-валидаторы
Ерорпровайдер бросаем на верстку (<ErrorProvider>)
биндим на его свойства 
HasError, ErrorMessage из view-model

class ErrorProvider : AdornerDecorator
*/

Делаем ErrorProvider для WPF, по принципу  ErrorProvider из Win-forms:
В верстке, внутри него контролируем wpf контролы. Связь между контролом и выводом алерта осуществляется через свойство Target.   Target="{Binding ElementName=txtFio}"

<ErrorProvider>
  <Label
                                Grid.Row="0" Grid.Column="0"
                                Content="Фамилия"
                                Target="{Binding ElementName=txtФамилия}"
                                Style="{StaticResource Content_Label}" />

<ErrorProvider />