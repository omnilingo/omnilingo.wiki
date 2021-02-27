# commonvoice-languagelearning project

## TODOs

Migrate this pad to somewhere other than the demo.hedgedoc.org (we might want to self-host it)


## Resources

https://cl.indiana.edu/~ftyers/cv/cv-corpus-6.1-2020-12-11/fi/validated.tsv

```
0525d5549e0afaeaf3676f08a0fec54679beea533ad9eba2bd8a15f2c6303026a49fe8ffacb59feda84e6a30d1bd502a93f65c7cbf0c0fe65c8f37e8f4055bca	common_voice_fi_23
997016.mp3	Ensimmäiselle miehelle sai kolme lasta.	2	0				fi	
```

https://cl.indiana.edu/~ftyers/cv/cv-corpus-6.1-2020-12-11/fi/clips/common_voice_fi_23997016.mp3

## MVP


**Backend**

* Load transcripts + audio from a CV database dump
    * first manually, but automating would be nice to have
* Order the transcripts by "difficulty" -- e.g. LM perplexity or char/sec
    * This can be a single offline process.

**Frontend**

* User can set a difficulty level
* Pulls clips in order of difficulty within a level
  * Start with one gap

## Future

* Cycles through 10 times, with gaps increasing.
  * e.g. starts with 10% gaps, goes through N in that level, then goes with 20% gaps, 30% gaps etc.
    * later this can be more adaptive
    
## API

/get_question

Parameters: `{}`

Response: 

```json
{
"path": "something.mp3",
"prompt": ["Text", null, "further text"],
"gaps": ["is"],
}
```

difficulty is a bucket of clips

/get_clips 

Parameters: `{"difficulty": 0.1}`


Response:

```json
{
   [ 
     {"id": "str",
      "transcript": ["This", "is", "a", "test","."],
      "audio_length": 20,
      "char_sec": 1.4} 
   ],
   [ 
     {"id": "str",
      "transcript": ["The", "quick", "brown", "fox","."],
      "audio_length": 10,
      "char_sec": 1.0} 
   ],
}
```


