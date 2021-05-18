De database die ik gebruik om data op te slaan is MongoDB. Om MongoDB te gebruiken heb je eerst een account nodig. Nadat je je account hebt aangemaakt kan je een nieuwe database aanmaken.
De structuur van MongoDB ziet er als volgt uit: Cluster -> Database -> Collections. Hierbij is het cluster het project waar de collections in staan. De databases zijn de verschillende databases voor de verschillende projecten die een
gebruiker heeft en een collection is een verzameling van data dat bij elkaar hoort in hetzelfde project.

Bij TraveBuddy ziet een collection er als volgt uit:

| _id | ObjectId |
| :---: | :---: |
| country | 'france' |
| :---: | :---: |
| capital | 'paris' |
| :---: | :---: |
| image | imageLink |
| :---: | :---: |
| days | 4 |
| :---: | :---: |
| type | 'citytrip' |
| :---: | :---: |
| likes | 20 |
| :---: | :---: |
| liked | false |
