# Modes

There are 3 modes: `person` mode, `interactive` mode, and `all` mode. Person mode will require you to know the person's name. Interactive mode is used for browsing and selecting the person you want. All mode will analyse every single conversation that has at least 5 messages (the threshold option).

## `person` mode

Person mode is started with `-p PERSON`.

```sh
python analyze.py -p "John Smith" ~/Downloads/fb-data
```

It then chooses the 5 most likely conversations that match the name given - for every word given it checks to see if said word exists in the folder name (say `johnsmith_8999ef`). If there are no matches in a given folder name, it will be ignored and won't show up in the search results. To have the script choose the most likely one (first one), specify the option `-n`. To increase the length of the search results shown, use the `-l` option.

```sh
python analyze.py -p "John Smith" -n ~/Downloads/fb-data
```

## `interactive` mode

Interactive mode starts with `-i`.

```sh
python analyze.py -i ~/Downloads/fb-data
```

You will be prompted to enter a search term that searches in the same way that `person` mode searches. The only thing different is that you can do this multiple times; after the best 5 options are presented, typing anything but the 4 indices will let you search again.

```
What conversation do you want to search for?
>>> John Doe
[0]    John Doe
[1]    John Smith
[2]    Johnny Depp
Enter index [0-2]: 3
What conversation do you want to search for?
```

## `all` mode

All mode runs the script on all of your conversations, but not on the ones that don't reach the minimum amount of messages. The data is output all into a folder `analyzed/`, with the `.tsv` suffix.

# Time periods

There are 3 available time deltas for you to aggregate your data. `hourly`, `monthly`, and `yearly`.

## `hourly`

In `hourly`, all data is aggregated based on what hour of day the message was sent. This is different from the other options in that it is based solely on the hour of day (24 only) and not, say, hour of day and what day it is.

You can use this to see your messaging habits.

## `monthly`

In `monthly`, all data is aggregated based on which month of which year the message was sent.

You can use this to see how your messaging habits change.

## `yearly`

In `yearly`, all data is aggregated based on what year the message was sent.