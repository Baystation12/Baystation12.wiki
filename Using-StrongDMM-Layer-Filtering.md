StrongDMM v1.x.x has a feature known as Layers Filter accessible in the Options dropdown, which allows you to filter visible mapped atoms by specific paths. This can be useful when mapping or debugging specific types of assets such as wiring, piping, and disposals. Unfortunately, StrongDMM does not currently have a way to save or import a filtering preset, so you'll have to set these manually each time you want to apply the filter.

Additionally, StrongDMM 2.x.x, being a from the ground up rewrite, is missing several features that 1.x.x contains, including Layer Filters, so if you want to use this feature, you'll need to downgrade to 1.x.x. The current latest v1 as of the time of writing can be found here: [https://github.com/SpaiR/StrongDMM/releases/tag/v1.9.1](https://github.com/SpaiR/StrongDMM/releases/tag/v1.9.1).

This page includes some recommended filters to apply when mapping or debugging an issue with a map, such as power not connecting. Each section shows an example of what the filters look like using the Torch medbay as an example. For comparison, here's the same area with no filtering applied except for the removal of the area overlay:

![StrongDMM_jDxCPtkbLp](https://user-images.githubusercontent.com/11140088/185983230-296ad209-d1e6-49de-8e1f-f10ecc5bd598.png)


# Power/Cables
- Disable all paths except `/turf`
- Enable the following subpaths:
	- `/obj/structure/cable`
	- `/obj/machinery/power`

![StrongDMM_YNJAmgEn3F](https://user-images.githubusercontent.com/11140088/185983410-d1a2cd7a-62ad-4922-baf2-f74a3d907f49.png)


# Atmospheric Pipes
- Disable all paths except `/turf`
- Enable the following subpaths:
	- `/obj/machinery/atmospherics`

![StrongDMM_62wCJN7yl1](https://user-images.githubusercontent.com/11140088/185983250-8c140ad0-fd9f-4936-810d-31aa7d47f27c.png)


# Disposal Pipes
- Disable all paths except `/turf`
- Enable the following subpaths:
	- `/obj/machinery/disposal`
	- `/obj/structure/disposaloutlet`
	- `/obj/structure/disposalpipe`

![StrongDMM_E4tgMeMCZw](https://user-images.githubusercontent.com/11140088/185983257-4dd243d1-d63a-4a90-94cc-5829f3716c1c.png)

