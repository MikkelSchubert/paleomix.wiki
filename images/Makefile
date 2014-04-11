all: bam_pipeline.png all_pipelines.png

%.png: %.dot
	dot -Tpng $< > $@

clean:
		rm -vf *.png