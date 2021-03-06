# OmniLingo dev meeting #2 notes: 6 Mar 2021

## Agenda:

1. Experimenting with distractors
    2. Distractors should be in a separate dictionary, not tied to each question (memory optimization)
    2. Also, rewriting backend's question selection - things will break once we change this part and it's too complex for me

2. Difficulty metrics
   1. How should they be stored, queried 
       2. What access patterns can we see so far?
           3. Random
           4. By difficulty (bucket)
       4. Proposal: have a list that only consists of clip IDs, sort them by difficulty function and save that somewhere

 
       3. Different tasks require different notions of difficulty
          4. There are different potential metrics, and these could be combined on 
          a per-task basis
          Metrics: Length(chars), Length(tokens), Length(seconds), Frequency(token)
          Compound metrics: chars/sec, average frequency
       4. The data can be stored in canonical order, and the orderings of it can be stored separately as pointers 
       5. Important benefits: We only need to store the question data once in a canonical order, creation of a new sorting order is basically traversing the original list. It gives flexibility to how we organise this stuff.
 
3. How tasks are represented and selected
   1. Object-based design?
       2. d33: I don't understand the front-end part of the problem and the concept, needs explanation
       3. The problem is we have one JS file that is ~600 lines long, the solution is to split each task into a separate file. + one file for utility functions and one file for driving/task selection.
           4. Sounds like even without object-based design, what we need is an interface detailing the common denominator
               5. Yes, I'm only using "object-based design" as shorthand for something like that, it doesn't have to be strict. I just want to have some defined interfaces as opposed to the mess that I've hacked together so far :)
       6. We need to look and document what we already have

4. Localisation?

    1. Fluent ? 
        2. Seems to rely on Node.js :( 
        3. Use on the backend? https://github.com/projectfluent/python-fluent
    4. https://github.com/omnilingo/omnilingo/issues/35

## Off the agenda

1. Landing page (Fran wants to come up with a demo first)