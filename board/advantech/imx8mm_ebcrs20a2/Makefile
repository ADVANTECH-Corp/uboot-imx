#
# Copyright 2022 Advantech
#
# SPDX-License-Identifier:      GPL-2.0+
#

ifneq ($(or $(ONFIG_TARGET_IMX8MM_EBCRS20A2_8G),$(CONFIG_TARGET_IMX8MM_EBCRS20A2_4G)),)
obj-y += imx8mm_ebcrs20a2.o

ifdef CONFIG_XPL_BUILD
obj-y += spl.o
obj-$(CONFIG_IMX8M_LPDDR4) += lpddr4_timing_ebcrs20a2_8G.o lpddr4_timing_ebcrs20a2_4G.o lpddr4_timing_ebcrs20a2_4G_micron.o
endif
endif
