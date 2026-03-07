/*
 * main.h
 *
 *  Created on: Mar 2, 2026
 *      Author: sufya
 */

#ifndef MAIN_H_
#define MAIN_H_

/* Stack Memory Calculation Macros*/
#define MAX_TASKS            5
#define TASK_STACK_SIZE      1024U
#define SRAM_START           0x20000000
#define SRAM_SIZE            ((128) * (1024) )
#define SRAM_END             ((SRAM_START) + (SRAM_SIZE))

#define IDLE_STACK_START     SRAM_END
#define T1_STACK_START       ((SRAM_END) - (1 * (TASK_STACK_SIZE)))
#define T2_STACK_START	     ((SRAM_END) - (2 * (TASK_STACK_SIZE)))
#define T3_STACK_START	     ((SRAM_END) - (3 * (TASK_STACK_SIZE)))
#define T4_STACK_START	     ((SRAM_END) - (4 * (TASK_STACK_SIZE)))
#define SCHED_STACK_START    ((SRAM_END) - (5 * (TASK_STACK_SIZE)))

#define TASK_RUNNING         0x00
#define TASK_BLOCKED         0xFF


//Global variables
uint8_t current_task;
uint32_t g_tick_count;

// Peripherals defines

#define SYSTICK_CLK_Hz       16000000U
#define SYST_CSR             0xE000E010 // Systick control status register
#define SYST_RVR             0xE000E014 // Systick Reload value register
#define XPSR_DUMMY_VAL       0x01000000
#define USAGEFAULT_ENABLE    19
#define MEMMANAGEMENTFAULT_ENABLE  17
#define BUSFAULT_ENABLE      18


//Function prototypes
__attribute__ ((naked))void init_scheduler_stack(uint32_t stack_start);
void Configure_Systick_Exception(uint32_t Freq);
void init_task_stack(void);
void enable_processor_faults(void);
void switch_sp_to_psp(void);
uint32_t get_psp_value(void);
void select_new_task(void);
void task_delay(uint32_t tick_count);
void unblock_tasks(void);
void update_global_tick_counter(void);
// Struct Definition

typedef struct Task_Control_Block
{
	uint32_t psp_value;
	uint32_t block_count;
	uint8_t  current_state;
	void    (*task_handler)(void);

} TCB_t;


#endif /* MAIN_H_ */
