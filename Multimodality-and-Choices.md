Decided to use LLaVa to summarize images into text, then get the embedding, why?

1- We do not have many images. If we change into multimodal embedding from CLIP, we can lose precision in terms of textual embeddings. We do not want that, or need that. Text is more important.

2- CLIP and sentence_embedding is obviously not compatible, that's why we would need to switch to CLIP (or ALIGN or something else) completely.

3- Our images are mostly graphs or flow diagrams. They can be explained better as textual summaries compared to image embeddings probably (need to test it of course).

4- If we get summaries of images, since these are text themselves we can use them with sentence_transformer or other textual embedding methods directly.