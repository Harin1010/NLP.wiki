`from bs4 import BeautifulSoup`

#### The beautifulsoup is used for cleaning the words from a given text 

`import urllib.request`

`import nltk`

`import matplotlib.pyplot as pieplot`

`from nltk.corpus import stopwords`

#### stop words are words that are repeated and they don't make a difference even if we remove them. 

`response = urllib.request.urlopen('https://en.wikipedia.org/wiki/SpaceX')`

#### The urllib.request.urlopen is used to open and crawl the targeted webpage

`html = response.read()`

`print(html)`

#### The output of the block is 
![]https://github.com/Harin1010/NLP/blob/f4f8be4a66364b4883a73db762ee3aa99c7f6e41/part1.PNG


#### used to check the values obtained to html

`soup = BeautifulSoup(html,"html5lib")`

#### in the soup variable in the above, the html word is removed from the extracted resulted text from the web page

`text = soup.get_text(strip=True)`

`print(text)`

![]https://github.com/Harin1010/NLP/blob/f4f8be4a66364b4883a73db762ee3aa99c7f6e41/part2.PNG

#### The output of above block

`tokens = [t for t in text.split()]`

#### text.split is used to split the text into tokens

`clean_tokens = tokens[:]`


`print(clean_tokens)`

![]https://github.com/Harin1010/NLP/blob/f4f8be4a66364b4883a73db762ee3aa99c7f6e41/part3.PNG

#### output after tokenising

![]https://github.com/Harin1010/NLP/blob/f4f8be4a66364b4883a73db762ee3aa99c7f6e41/part4.PNG

#### output after conversion into key value pairs

![]https://github.com/Harin1010/NLP/blob/f4f8be4a66364b4883a73db762ee3aa99c7f6e41/part5.PNG

#### graph output with the stopwords 

`for token in tokens:`

    `if token in stopwords.words('english'):`

        `clean_tokens.remove(token)`
#### We have used the stopwords.words('english') to get the list of stop words in the english language and then compared the resulted tokens with the existing set and  then removed the stopwords with the help of clean


`new_token = []`

`for f1 in clean_tokens:`
    `i=0`
    `for f2 in clean_tokens:`
        `if (f1 == f2):`
            `i=i+1`
        `if(i == 5):`
            `new_token.append(f1)`
            `break`
      #### The above code block restricts the words whose frequency is less than 5     

`freq = nltk.FreqDist(new_token)`
#### nltk.FreqDist is used to get the frequency distribution for the clean_tokens set



`freq.plot(10, cumulative=False)`

####The plot from matplotlib is used for plotting the graph

![]https://github.com/Harin1010/NLP/blob/f4f8be4a66364b4883a73db762ee3aa99c7f6e41/part6.PNG
#### the above output shows the graph after removal of the stopwords and only the top 10 high frequency words
