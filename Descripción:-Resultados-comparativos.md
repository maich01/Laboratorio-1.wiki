<img width="691" height="451" alt="image" src="https://github.com/user-attachments/assets/8cdb96d2-4c72-4448-aec4-0dec8c4ced11" />

El DNN tuvo el mejor desempeño general, con buen balance entre train, val y test.

El RandomForest muestra overfitting, ya que en train llega casi a 1.0 de accuracy pero baja notablemente en val y test.

El kNN no presenta overfitting, pero su rendimiento global es más bajo.

Yo seleccionaría el DNN para producción, porque ofrece el mejor compromiso entre rendimiento y generalización.