This article explains how to inherit a WPF window from a custom base class with a type parameter rather than inheriting the default Window class.

Well, since each window is comprised of two partial classes, inheritance needs to be implemented in both.  
* First is the .cs file in which inheritance is done with C# syntax:  
`public partial class MyWindow : MyBaseWindow<MyGenericTypeParameter>`  
  
* Second is introducing the same base class in the XAML file which is the other part of this class but in XAML language.  

`<UIL:myBaseWindow x:Class="myNamespace.myWindow"`  
    `xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"`  
    `xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"`  
    `xmlns:UIL="clr-namespace:MyBaseWindowNamespace;assembly=MyBaseWindowAssembly"`  
    `xmlns:DDB="clr-namespace:MyDataAccessNamespace;assembly=MyDataAccessAssembly"`  
    `x:TypeArguments="DDB:MyGenericTypeParameter" Height="454">`  

DDB, UIL, and x are the xml namesaces and are the names that you can choose.  
The assembly part is also optional if you are refering to a base class that resides in the same assembly as the derived window.

Code can explain this best, so please take a look at the implementations here:
- [XAML](https://github.com/MohammadChamanpara/Ghanavaat/blob/master/code/SubSystems/APM_GlobalForms/Bank/frm_glb_bank.xaml)  
- [CS](https://github.com/MohammadChamanpara/Ghanavaat/blob/master/code/SubSystems/APM_GlobalForms/Bank/frm_glb_bank.xaml.cs)  

The following Window is an example of having a generic window with multiple type arguments:
- [XAML](https://github.com/MohammadChamanpara/Ghanavaat/blob/master/code/SubSystems/APM_Accounting/acc_document/frm_acc_document.xaml)  
- [CS](https://github.com/MohammadChamanpara/Ghanavaat/blob/master/code/SubSystems/APM_Accounting/acc_document/frm_acc_document.xaml.cs)

Cheers!