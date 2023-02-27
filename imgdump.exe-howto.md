## Usage: 

ImgDump <ImageFileName> <OutputFile> [All] [Metadata] [Partitions] [Packages] [Packages:Summary] [CertificatesOnly] [Subdirectories]

ImageFileName- Image file can be a FFU or VHD

OutputFile- File to output report

[All]- Optional\Default: Displays all information

[Metadata]- Optional: Displays the Metadata section.

[Store]- Optional: Displays the Store information.

[Partitions]- Optional: Displays the Partition information.

[Registry]- Optional: Displays the Registry information.

[Packages]- Optional: Displays the Package information.

[Packages:Summary]- Optional: Does not list all the file info for each package.

[CertificatesOnly]- Optional: Only displays the Certs data

[Subdirectories]- Optional: Process all images matching <ImageFileName> in subdirectories.

## Examples:
		ImgDump flash.ffu Dump.txt

		ImgDump flash.ffu Dump.txt Metadata

		ImgDump flash.ffu Dump.txt Metadata Partitions

		ImgDump flash.vhd Dump.txt Packages

		ImgDump flash.vhd Dump.txt Partitions Packages:Summary

		ImgDump *.ffu Dump.txt CertificatesOnly

		ImgDump *.vhd Dump.txt CertificatesOnly Subdirectories
