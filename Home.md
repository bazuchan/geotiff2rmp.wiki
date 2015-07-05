# GeoTiff2RMP
A
 simple command-line converter from GeoTiff raster format with WGS84 projection to RMP fromat used by Magellan Triton/Explorist GPS units.

Code was based on RMPCreator project https://github.com/antalos/RMPCreator, but got a few important improvements.

## Dependencies:

1. python2.7
1. gdal binaries
1. pillow (python-pil)
1. rasterio (optional, https://github.com/mapbox/rasterio)
1. python-gdal (optional)

## Restrictions:

input map should be in WGS84 projection
only tested on linux (other OS untested)
license is unclear, due to no license file in RMPCreator project - ask antalos@gmail.com for licence

## Example usage:

Convert map to WGS84 projection:
* gdalwarp -t_srs WGS84 -tr 0.00014 0.000077 -overwrite Arbalet-MO_All_300DPI.map arbalet_wgs84.tiff
* The _correct_ command is gdaltransform. I don't know the syntax.
* best to break up large maps and make into individual rmp maps or combine into single rmp map.

Run GeoTiff2RMP:
* ./geotiff2rmp.py -o arbalet.rmp arbalet_wgs84.tiff

Unpack the map, add appropriate cvg_map.msf and cprt_txt.txt then repack file.

Upload map to your Magellan unit and mark it to display

## Bugs

Poor cvg_map.msf format does not display map details properly on GPS.
* fix geotiff2rmp.py: craft_description_file. _(Format problem here - edit wiki to see layout.)_

 `    def craft_description_file(self):`
         `descfile = ';Map Support File: Contains Meta Data Information about the Image\r\n'`
         `descfile += 'IMG_NAME = %s\r\n' % (self.map_name) # Name of map displayed not filename`
         `descfile += 'PRODUCT = %s\r\n' % (self.map_group)`
         `descfile += 'PROVIDER = %s\r\n' % (self.map_prov)`
         `descfile += 'IMG_DATE = %s\r\n' % (time.strftime('%d.%m.%Y %H:%M:%S'))`
         `descfile += 'IMG_VERSION = %s\r\n' % (self.map_ver)`
         `descfile += 'MAP_COUNT = %s\r\n' % (self.map_count)`
         `descfile += 'IMAGE_BB = %s\r\n' % (self.map_bbox('????')) # %f, %f' % tl, %f, %f' % br - test`
         `descfile += 'Version = 31\r\n'    # this line is a bug`
         `descfile += 'BUILD=\r\n'          # this line serves no purpose`
         `descfile += 'VENDOR_ID = -1\r\n'  # this line serves no purpose`
         `descfile += 'REGION_ID = -1\r\n'  # this line serves no purpose`
         `descfile += 'MAP_TYPE = TNDB_RASTER_MAP\r\n'`
         `descfile += 'COPY_RIGHT_INFO = %s\r\n' % (self.map_cprt) # if cprt_txt.txt not supported`
         `descfile += 'COPY_RIGHT_LOCATION = cprt_txt.txt\r\n'`
 		`descfile += 'CONTACT_INFO = %s\r\n' % (self.map_contact)`
         `descfile += 'ADDITIONAL_COMMENTS = Created with geotiff2rmp.py\r\n'`
 		`self.rmpfile.append_from_string('cvg_map.msf', descfile)`

    `def craft_resourse_files(self):`
         `for i in ['chunk.ics', 'BMP4BIT.ICS', 'cprt_txt.txt']:`
             `self.rmpfile.append_from_file(i, self.resdir + '/' + i)``

* Reference: (http://tourist.kharkov.ua/phpbb/viewtopic.php?f=118&t=62113&start=225#p1536896)

## Questions

Q. How to uppack Map file?
* [Magellan_map_packer_unpacker_04.exe](http://sendfile.su/1083976)

Q. More Help
* Contact Author here.