# Algorytm-rozpoznawania-twarzy-metod-Eigenfaces
Aplikacja implementuje system rozpoznawania twarzy metodą "eigenfaces". Metoda ta jest pobieżnie opisana w samym skrypcie, 
dłuższy opis można przeczytać w poniższych artykułach (na nich bazowałem swoją implementacje):
- https://www.researchgate.net/publication/260880521_Face_Recognition_Using_Eigenface_Approach
- http://www.mit.edu/~9.54/fall14/Classes/class10/Turk%20Pentland%20Eigenfaces.pdf 
- https://km.pcz.pl/konferencja/dokumenty/MMFT2017/Caban%20L.pdf


Do aplikacji dołączyłem dwie przykładowe bazy danych:
- Yale Face Database - http://cvc.cs.yale.edu/cvc/projects/yalefaces/yalefaces.html
- AT&T Database of Faces - https://www.kaggle.com/datasets/kasikrit/att-database-of-faces

Aplikacja powinna teoretycznie działać na dowolnej bazie, natomiast w przypadku formatu innego niż '.pgm' należy zamienić instancje wywoływania
tego rozszerzenia na format danej bazy.
Sama metoda eigenfaces ma też swoje ograniczenia - jest bardzo sensytywna na zmiany w oświetleniu oraz zmiany w orientacji zdjęć (trzeba się upewnić
że testowe zdjęcie jest dokładnie dopasowane do zdjęć z bazy).
