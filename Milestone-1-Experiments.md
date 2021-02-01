# Commands
These are the commands which will be run on the input in order to generate some output.
For the purposes of this documentation, any input files will be referred to as `in<n>` (so `in0` for the first input file, `in1` for the second etc.) and output files will be referred to as `out<n>`.

* `cp in0 out0` Simply copying the input to be the output
* `cat in0 in0 > out0` Make the output the concatenation of input with itself
* `cat in0 in1 > out0` Make the output be the concatenation of two different inputs
* `cp in0 out0 && truncate -r in1 out` Increase/Decrease the size of the input to form the output. (Here `in1` can be larger or smaller than `in0`, yielding different results)
* ~~`cp in0 out && dd if=/dev/random of=out bs=1 count=1 seek=<size of in0/2> conv=notrunc`~~ `cp in0 out && printf ' ' | dd of=out bs=1 count=1 seek=<size of in0/2> conv=notrunc` Change a byte half way through the file to create the output. (This was changed to give reproducible results, a space character was chosen as it is the first printable character in the UTF-8 encoding)

Due to an problem uncovered in testing, the above commands have been modified so that if the input file is copied to make the output file after having done other operations, which is the case in the final 2 commands, the copy is moved to the beginning to avoid making changed to the input files directly.

# Inputs
The specific content of the inputs for the above commands is not too important, so it can be generated as needed using commands such as ~~`dd if=/dev/random of=in0 bs=1024 count=1`~~ `dd if=/dev/zero of=in0 bs=1024 count=1` (I have decided to use `/dev/zero` instead of `/dev/random` to make the inputs reproducible) to create a random file of 1KiB size. The `bs` and `count` arguments can be modified to adjust the size of the resulting file.

There will be several levels of size used for the inputs for the experiments, ranging from blobs smaller than the configured BLAKE3ZCC block size (8KiB) up to blobs approaching the maximum size the storage server can handle which will be configured to be around 1GiB. Within each of these levels there will be inputs which align with the block size, i.e. blobs of size (n\*8)KiB where n is an integer. There will also be inputs which do not align, therefore being of size (n\*8 + m)KiB where n is an integer and m is a real number in the range 0 < m < 8. Where there are multiple input files there will be combinations of these sizes of file.

## One block inputs
One block inputs will refer to inputs containing blobs of size <= 8KiB, these should require no decomposition, so the results will be expected to be similar for both BLAKE3ZCC and SHA256. The experiments will use blobs of 1KiB, 8KiB, 1.5KiB and 7.5KiB. As mentioned above these will be combined in multi-input commands in all of the different ways available.

## Small multi-block inputs
Small multi-block inputs will be those which are no more than 5 blocks in size, meaning they are <= 40KiB. In this range I will start at 8KiB + 1 Byte, and add an extra 8KiB repeatedly whilst still within the defined range. I will also used aligned values starting at 16KiB and again increasing by 8KiB. At this point I will also gather some data with the blocks misaligned by varying sizes, so for example 8KiB + (8KiB - 1 Byte). Using the data gathered here I will make a judgement on whether or not this size of the trailing data makes a difference to the scaling of the performance, and therefore whether it is worth continuing to gather such data as the input sizes increase.

## Low-Medium inputs
Once on to medium sized inputs I will decrease the resolution of the sampled data somewhat, so in the range of 40KiB < n <= 520KiB, which is 6 to 65 blocks I will increment in steps of 4 blocks, or 32KiB, again using input sizes both aligned and unaligned.

## High-Medium inputs
Here I will increment in steps of 8 blocks, or 64KiB, in the range of 520KiB < n <= 1544KiB. This gives be coverage in the range of 66 to 194 blocks, a difference of 128.

## Large inputs
I will define large inputs as the range of 2MiB < n <= 50MiB. Obviously, things larger than 50MiB are possible, and by definition still large. I will leave this cut-off open to reevaluation once some data has been collected, if I feel that larger inputs are necessary I will increase this value. At this range I will step in 4MiB increments, as this will line up nicely with the sizes chosen here.

## Huge inputs
I will do tests on input blobs around the maximum size that the storage back end can handle for individual blobs. I will also do test which create output blobs around the maximum size too. In the setup as I have it defined currently, this maximum is 565125120 bytes. I will test in a 10MiB range above and below this value with 1MiB steps. When going above this value, the SHA256 hashing should fail, but the BLAKE3ZCC should continue to work. So for inputs that will require a range of 529MiB to 549MiB. To generate outputs of that size, I will need various combinations of input sizes, such as 264.5MiB to 274.5MiB for both blobs, one blob in the 529-549 range.

# Update
The inputs described above have proved to be too many, which is to say that the fact that they are combined in pairs creates far too many data sets when using the above definitions. In order to keep things feasible I will instead take 4 values from the ranges defined above, which results in 12 combinations per range of input sizes when considering that each must be used as the first input and the second input.