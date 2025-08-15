# Overview

This is a comprehensive Bible quiz game built with React and Express, featuring an interactive quiz experience with multiple game modes, character selection, achievements, and accessibility features. The application provides biblical education through engaging gameplay, including story mode chapters, daily challenges, and various difficulty levels. It emphasizes accessibility with text-to-speech functionality, customizable settings, and inclusive design patterns.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **React with TypeScript**: Modern component-based architecture using functional components and hooks
- **Routing**: Wouter for lightweight client-side routing
- **UI Framework**: Shadcn/UI components with Radix UI primitives for accessibility
- **Styling**: Tailwind CSS with custom biblical theme colors and design system
- **State Management**: Custom context providers for game state, audio, and speech functionality
- **Data Fetching**: TanStack Query (React Query) for server state management

## Backend Architecture
- **Express.js**: RESTful API server with TypeScript
- **Database Layer**: Drizzle ORM with PostgreSQL, using Neon Database for serverless deployment
- **Storage Pattern**: Repository pattern with in-memory fallback (MemStorage) for development
- **Session Management**: Express sessions with PostgreSQL session store
- **API Design**: Resource-based REST endpoints for users, questions, game sessions, and progress tracking

## Core Features
- **Game Modes**: Story mode with sequential chapters, quick quiz mode, and daily challenges
- **Character System**: Biblical character selection with personalized experience
- **Achievement System**: Progress tracking with badges, points, and completion rewards
- **Accessibility**: Comprehensive text-to-speech, high contrast mode, and screen reader support
- **Audio System**: Sound effects and background music with volume controls
- **Progress Tracking**: User statistics, streaks, and category-based progression

## Database Schema
- **Users**: Player profiles with statistics, achievements, and preferences
- **Questions**: Categorized biblical questions with difficulty levels and explanations
- **Game Sessions**: Active and completed game state tracking
- **User Progress**: Category-specific progression and completion tracking
- **Daily Challenges**: Time-based challenge system with unique questions

## External Dependencies

- **Neon Database**: Serverless PostgreSQL hosting for production data storage
- **Radix UI**: Accessible component primitives for form controls and interactive elements
- **Tailwind CSS**: Utility-first CSS framework for rapid UI development
- **Drizzle ORM**: Type-safe database ORM with migration support
- **TanStack Query**: Server state management and caching
- **Web Speech API**: Browser-native text-to-speech functionality
- **Web Audio API**: Sound generation and audio effects
- **Embla Carousel**: Touch-friendly carousel components
- **React Hook Form**: Form validation and management
- **Zod**: Runtime type validation and schema parsing
- **Date-fns**: Date manipulation and formatting utilities