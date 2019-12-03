Welcome to the Machine-Learning wiki!

# Projeto: Titanic: Machine Learning from Disaster 
Com o objetivo de identificar quais passageiros sobreviveram ao acidente do Titanic, um dos maiores e mais conhecidos acidentes marítimos da história, utilizei alguns algoritmos de classificação para criar modelos preditivos. Nestes modelos foram utilizadas:
Métricas como _accuracy_score _e _confusion_matrix_.
Métodos de validação como _train_test_split _e _StratifiedKFold_.
Técnicas de pré-processamento como StandardScaler e OneHotEncoder.

### Informações importantes:
**Kaggle**: https://www.kaggle.com/c/titanic
**Algoritmos utilizados**: KNN; SVM; Redes neurais (keras); Random Forest; Árvore; Naive Bayes; Regressão logística; e 
Ensemble.
**OBS**: _Método Ensemble é uma técnica de ML na qual utilizamos uma combinação de modelos com o intuito de otimizar o modelo preditivo._


### **Data Dictionary**:
**Variable**	       **Definition**	                                                                  **Key**
survival          	Survival	                                                                   0 = No, 1 = Yes
pclass	                Ticket class	                                                         1 = 1st, 2 = 2nd, 3 = 3rd
sex	                Sex	
Age	                Age in years	
sibsp	                of siblings / spouses aboard the Titanic	
parch	                of parents / children aboard the Titanic	
ticket	                Ticket number	
fare	                Passenger fare	
cabin	                Cabin number	
embarked	        Port of Embarkation	                             C = Cherbourg, Q = Queenstown, S =Southampton
 


# Projeto: Breast Cancer Wisconsin Diagnostic

O dataset(data) referente a este projeto contém dados referente a diversos cânceres e seus respectivos diagnósticos(maligno ou não maligno). 
Os testes nos modelos gerados foram feitos com a utilização de _StratifiedKFold_.
 

### Informações importantes:
**Kaggle**: https://www.kaggle.com/uciml/breast-cancer-wisconsin-data
**Algoritmos utilizados**: KNN; SVM; Redes neurais (keras); Random Forest; Árvore; Naive Bayes e Regressão logística