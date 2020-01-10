# Regras de negócio  

|Id|Regra|
|--|-----|
|RN001|Formato da matrícula dos funcionários deve obedecer a expressão regular:  [0-9]{4}|
|RN002|Formato do código do material deve obedecer a expressão regular:  [0-9]{3}[.][0-9]{0-9}|
|RN003|Não deve ser possível alocar funcionários a projetos finalizados.|
|RN004|Não deve ser possível alocar materiais a projetos finalizados.|
|RN005|Ao finalizar um projeto, os materiais restantes devem ser removidos.|
|RN006|Ao finalizar um projeto, este deve ter seus funcionários removidos.|
|RN007|Não deve ser possível editar uma movimentação.|
|RN008|Todo projeto deve possuir um almoxarifado associado.|
|RN009|Deve haver um almoxarifado geral, não associado a nenhum projeto. Este almoxarifado é único e indeletável.|
|RN010|Há duas operações atômicas sobre a quantidade de materiais nos almoxarifados: adição e remoção.|
|RN011|Entradas devem ser destinadas a um almoxarifado.|
|RN012|Saídas devem ser originadas de um almoxarifado e destinadas a outro.|
|RN013|Sobras devem ser originadas de um almoxarifado.|

# Formato dos dados  
  
Funcionário  
Id: Int < 10000  
Nome: String  
Cargo: String  
Projetos: List<Funcionario>  
  
Material  
Id: Int < 10000000000  
Descrição: String  
Preço: Decimal > 0  
Categoria: Int => Id/10000000  
  
Projeto  
Id: Int  
Nome: String  
Funcionários: List<Funcionário>  
Inicio: DateTime  
Término: DateTime > Data de inicio  
AlmoxarifadoId: Int  
  
Almoxarifado  
Id: Int  
Quantidades: List<QuantidadeMaterial>  
  
QuantidadeMaterial  
AlmoxarifadoId: Int  
MaterialId:Int  
Quantidade: Int > 0  
  
Movimentação  
Id: Int  
Data: DateTime => DateTime.Now  
MaterialId: Int  
Quantidade: Int  
List<Almoxarifado>: Almoxarifados //Aqui o primeiro é o de origem e o segundo de destino. Se houver apenas um dos dois, como no caso da compra e sobra, apenas o primeiro elemento será utilizado.  
Tipo: String  