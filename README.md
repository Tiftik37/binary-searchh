# binary-searchh

[7, 5, 1, 8, 3, 6, 0, 9, 4, 2] dizisinin Binary Search Tree (BST) kurallarına göre (küçükler sola, büyükler sağa) yerleşim aşamaları şu şekildedir:

Aşama Aşama Yerleşim:
7: Dizinin ilk elemanı olduğu için Root (Kök) düğümdür.

5: 7'den küçük olduğu için 7'nin soluna yerleşir.

1: 7'den küçük (sola git), 5'ten küçük olduğu için 5'in soluna yerleşir.

8: 7'den büyük olduğu için 7'nin sağına yerleşir.

3: 7'den küçük (sol), 5'ten küçük (sol), 1'den büyük olduğu için 1'in sağına yerleşir.

6: 7'den küçük (sol), 5'tan büyük olduğu için 5'in sağına yerleşir.

0: 7'den küçük (sol), 5'ten küçük (sol), 1'den küçük olduğu için 1'in soluna yerleşir.

9: 7'den büyük (sağ), 8'den büyük olduğu için 8'in sağına yerleşir.

4: 7'den küçük (sol), 5'ten küçük (sol), 1'den büyük (sağ), 3'ten büyük olduğu için 3'ün sağına yerleşir.

2: 7'den küçük (sol), 5'ten küçük (sol), 1'den büyük (sağ), 3'ten küçük olduğu için 3'ün soluna yerleşir.

Ağaç Yapısının Özeti:
Root: 7

7'nin Solu: 5 | Sağı: 8

5'in Solu: 1 | Sağı: 6

1'in Solu: 0 | Sağı: 3

8'in Sağı: 9

3'ün Solu: 2 | Sağı: 4
