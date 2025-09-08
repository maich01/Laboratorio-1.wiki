<img width="691" height="451" alt="image" src="https://github.com/user-attachments/assets/a3a7f54e-d6e0-4211-a8b1-76d21b5058b9" />

El DNN tuvo el mejor desempeño general, con buen balance entre train, val y test.

El RandomForest muestra overfitting, ya que en train llega casi a 1.0 de accuracy pero baja notablemente en val y test.

El kNN no presenta overfitting, pero su rendimiento global es más bajo.

Yo seleccionaría el DNN para producción, porque ofrece el mejor compromiso entre rendimiento y generalización.